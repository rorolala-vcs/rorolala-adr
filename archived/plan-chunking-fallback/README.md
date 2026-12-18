---
base-commit: c05e8bd
date: 2026-12-18
work-on: wip/chunking-fallback
---

# 强化无特化策略时的回退分块

## Goal

没有强制 cut、没有扩展名策略认领时，存储按内容而不是只看前 8 KiB 是否含零字节来选择文本、结构化二进制或高熵媒体的切法，并让文件写入与传输写入得到同一选择。`Cdc` 升级为表驱动、归一化的 FastCDC 等价实现，UTF-16/UTF-32 文本能按文本压缩与行边界切分，已注册策略能凭内容签名在传输路径被识别。切法仍不写入 manifest，已有对象读取不受影响。

## Decisions

| Decision     | Value                                                                                                                                               | Why                                                                                                                      |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `Cdc` 形状   | 不新增 `Chunking` 变体，替换 `Cdc::split` 内部实现                                                                                                  | 切法从不写入 manifest，替换实现不影响已有对象；调用点和 API 保持稳定                                                     |
| FastCDC 结构 | 256 项静态 `GEAR` 表，由 splitmix64 从 `0..=255` 生成；`min` 后到 `normal` 前用更严的掩码，`normal` 后用更松的掩码                                  | 表查找替代逐字节 splitmix64；归一化双掩码收窄块长分布，减少极小与命中 `max` 的块                                         |
| 文本编码     | 识别 ASCII/UTF-8、UTF-16 LE/BE、UTF-32 LE/BE；`Text` 按编码宽度寻找行尾                                                                             | UTF-16/32 含零字节，不能被判成二进制；按宽度切行才能保持整行复用                                                         |
| 编码选择     | 文本用 `Codec::Zstd`，ZIP 与高熵媒体用 `Codec::Raw`，其余沿用存储配置的 codec                                                                       | 已压缩内容再压缩没有收益；高熵规则命中后不再走全局 codec                                                                 |
| 抽样         | 头、中、尾各 8000 字节窗口，文件路径用 `Seek` 与 `Read` 同步读取，传输路径对同一内容按同偏移切片                                                    | 只读前 8 KiB 看不到 MP4 `mdat` 等后部载荷；同一内容加同一总长必须在两条路径得到同一样本                                  |
| 文本阈值     | `TEXT_CUT_FROM = 4 KiB`，切法 `Text { min: 1024, average: 4096, max: 16384 }`                                                                       | 保持现有行为                                                                                                             |
| 高熵阈值     | 抽样字节的 Shannon 熵不低于 `7.5` bits/byte，且总长不小于 `256 KiB`                                                                                 | 压缩媒体与随机数据的熵通常接近 8；结构化二进制通常明显更低                                                               |
| 高熵块长分级 | `256 KiB` 到 `4 MiB` 用 `16K/64K/256K`；`4 MiB` 到 `64 MiB` 用 `64K/256K/1M`；`64 MiB` 以上用 `256K/1M/4M`                                          | 块长随文件规模放大，控制 manifest、帧头和 pack 索引的固定开销                                                            |
| 结构化二进制 | 非文本、非高熵、总长不小于 `256 KiB` 用 `16K/64K/256K`                                                                                              | 保持编辑局部性，配合 FastCDC 改善块长稳定性                                                                              |
| 内容识别策略 | `Policy` 新增必需方法 `recognizes(content: &[u8]) -> bool`；`PolicyEntry` 新增 `recognizes: fn(&[u8]) -> bool`；生成的注册表新增 `claiming_content` | 传输接收路径没有扩展名，内容签名让文件写入与传输写入选中同一策略；`psd-basic`、`blend-basic`、`maya-binary-basic` 先实现 |
| 选择顺序     | 强制 cut，扩展名认领，内容签名策略，ZIP 魔数，文本，高熵分级，结构化二进制，`Whole`                                                                 | 保留现有优先级，新增内容识别与熵分级                                                                                     |
| 文档         | 更新 `book/vcs-knowledge/chunk.md` 与 `book/vcs-knowledge/storage.md`，同时修正 ZIP 边界与策略列表漂移                                              | 文档需要描述新顺序、阈值与真实策略列表                                                                                   |

## Steps

### S1. 用归一化 FastCDC 替换 `Cdc` 内部实现

- **Files**: `modules/chunking/src/chunk.rs` 的 `Cdc::split`、`mask_for`、`gear`、`Cdc` 文档注释与 `chunk::tests`
- **Change**: 现在的 `Cdc::split` 每个字节调用 `gear(byte)` 做 splitmix64，只用一个 `mask_for(average)`；改为启动时从常量 `GEAR: [u64; 256]` 查表，`target` 取 `average` 向上取整的 2 的幂，`target` 之前用更严掩码（多一位），`target` 之后用更松掩码（少一位），仍由 `min` 与 `max` 界住。新增测试覆盖边界、覆盖性、确定性、插入后的局部扰动、大小分布不会超过 `max`，并更新文档中 `average` 与实际均值关系的描述。
- **Verify**: `cargo test -p rorolala-chunking chunk::tests`
- **Status**: done 2026-12-18

### S2. 让 `Text` 按 UTF-16 与 UTF-32 的行尾切分

- **Files**: `modules/chunking/src/chunk.rs` 的 `Text::split`、`line_end_after` 与 `chunk::tests`
- **Change**: 现在 `line_end_after` 只查找 `b'\n'` 并返回其后一位；改为从内容开头识别 UTF-8/ASCII（宽度 1）、UTF-16 LE/BE（宽度 2）与 UTF-32 LE/BE（宽度 4），按对应字节序列寻找行尾并把切点移到整行之后。超长行仍按 `max` 截断，不改变覆盖性。新增测试验证 UTF-16 LE/BE 与 UTF-32 LE/BE 的切点在行尾、插入一行后其余行块可复用、同一内容重复切分一致。
- **Verify**: `cargo test -p rorolala-chunking chunk::tests`
- **Status**: done 2026-12-18

### S3. 给策略增加内容签名识别

- **Files**: `modules/chunking/src/policy.rs` 的 `Policy` 与 `PolicyEntry`；`modules/chunking/src/policies/psd_basic.rs`、`blend.rs`、`maya_basic.rs`；`modules/chunking/build.rs`、`modules/chunking/tmpl/registry.tmpl`、生成的 `modules/chunking/src/registry.rs` 与 `modules/chunking/src/policies/mod.rs`；`modules/chunking/src/lib.rs` 测试
- **Change**: `Policy` 增加 `fn recognizes(content: &[u8]) -> bool`。`PsdBasic` 检查 `8BPS` 与版本 1，`Blend` 复用其头部布局检查，`MayaBasic` 检查 `FOR4`/`FOR8` 与 `Maya` 标记。`build.rs` 把函数指针写进 `PolicyEntry`，模板新增 `claiming_content(content: &[u8]) -> Option<&'static PolicyEntry>`，按名字顺序返回第一个识别成功的策略。测试验证三个策略的合法签名被识别、未知字节不被识别、生成表与策略名一致。
- **Verify**: `cargo build -p rorolala-chunking && cargo test -p rorolala-chunking`
- **Status**: done 2026-12-18

### S4. 用头中尾抽样替换只读开头，并修正文本判断

- **Files**: `modules/storage/src/protocols/rorolala/choice.rs` 的 `choose_for_file`、`read_magic`、`is_text`；`modules/storage/src/protocols/rorolala/consts.rs` 的 `SNIFF_LEN` 与新抽样常量；`modules/storage/src/protocols/rorolala/backend.rs` 的 `accept`；`modules/storage/src/protocols/rorolala/tests.rs` 的 `what_a_store_cuts_by_the_bytes_it_was_handed` 与 `the_choice_is_a_container_taken_apart_or_the_content_itself`
- **Change**: 现在 `choose_for_file` 只读开头 8000 字节，`accept` 只传开头切片。改为构造三个窗口的 `Sample`：文件长度不超过 24000 字节时取整段，否则取偏移 `0`、`(len - 8000) / 2`、`len - 8000` 的窗口；文件路径用同一个 `File` 句柄 `Seek` 与 `Read` 读取，`accept` 从内存内容按同一偏移切片。`choose_for` 改为接收 `Sample` 与总长。`is_text` 在抽样上检测 UTF-16/UTF-32 BOM 或零字节交替模式，否则要求无零字节且可打印与控制字符比例达标。新增测试验证 UTF-16 LE/BE 与 UTF-32 文本得到 `Codec::Zstd` 与 `TEXT_CUT`，含零字节的二进制仍判为二进制，文件路径与 `accept` 对同一内容和长度得到相同时样本。
- **Verify**: `cargo test -p rorolala-storage protocols::rorolala::tests`
- **Status**: done 2026-12-18

### S5. 把熵分级与内容策略识别接入 `choose_cut`

- **Files**: `modules/storage/src/protocols/rorolala/consts.rs` 的 `TEXT_CUT`、`BINARY_CUT`、新增熵阈值与三档块长常量；`modules/storage/src/protocols/rorolala/choice.rs` 的 `choose_for`、`choose_cut`、新增熵计算函数；`modules/storage/src/protocols/rorolala/tests.rs`
- **Change**: 现在 `choose_cut` 依次检查强制 cut、扩展名认领、ZIP 魔数、文本、二进制 CDC、`Whole`。改为在扩展名认领之后调用 `crate::claiming_content` 选择内容签名策略，再接 ZIP、文本、高熵分级、结构化二进制与 `Whole`。高熵判断用抽样字节直方图计算 Shannon 熵，按 `256 KiB`、`4 MiB`、`64 MiB` 三档返回对应 `Cdc`，并让该分支返回 `Codec::Raw`；结构化二进制继续用 `BINARY_CUT`。测试覆盖每个分支：文本、ZIP、内容签名 PSD/Blend/Maya、高熵三档、结构化二进制、小文件 `Whole`，以及同一内容在文件路径与 `accept` 路径选择一致。
- **Verify**: `cargo test -p rorolala-storage protocols::rorolala::tests`
- **Status**: done 2026-12-18

### S6. 更新书内存储与分块文档

- **Files**: `book/vcs-knowledge/chunk.md` 的 `General splitting methods`、`Cdc`、`Text`、`Zip`、`Policy` 小节；`book/vcs-knowledge/storage.md` 的 `How to choose encoding and chunking on write` 小节
- **Change**: 把 `Cdc` 描述改为表驱动归一化实现，补充 UTF-16/UTF-32 行切分与 FastCDC 说明；把选择顺序改为强制 cut、扩展名认领、内容签名策略、ZIP、文本、高熵分级、结构化二进制、`Whole`，并写明熵阈值与三档块长。把 ZIP 描述改为只切成员数据区，头部属于间隙区间；策略列表补上 `maya-binary-basic`。
- **Verify**: `python .agents/skills/write-documents/scripts/check_symbols.py book/vcs-knowledge/chunk.md book/vcs-knowledge/storage.md`
- **Status**: done 2026-12-18

### S7. 记录 changelog

- **Files**: `dev/CHANGELOG-DETAILS.md` 与生成的 `CHANGELOG.md`
- **Change**: 加载 `changelog-entry` 技能，按它给出的 `cargo changelog` 流程把 `rorolala-chunking` 与 `rorolala-storage` 的行为变化记入 `dev/CHANGELOG-DETAILS.md`，并生成 `CHANGELOG.md`。正文写清 `Cdc` 实现替换、文本识别、回退分级与传输路径内容识别，不记录本次审计过程。
- **Verify**: `cargo changelog render-summary` 退出码为 0，生成的 `CHANGELOG.md` 与 `dev/CHANGELOG-DETAILS.md` 一致
- **Status**: done 2026-12-18

### S8. 跑完本改动触达的检查

- **Files**: 无源码改动
- **Change**: 运行本改动触达的检查和门禁。若本机 `modules/chunking/corpus/` 下存在被忽略的真实版本文件，运行 `cargo dev chunker --score` 并提交被更新的 `SCORE.md`；没有版本文件时 harness 会跳过对应策略，不改动已提交的记录。
- **Verify**: `cargo ci fmt && cargo ci test && cargo ci clippy && cargo ci doc && cargo ci generated`
- **Status**: done 2026-12-18

## Verification

本改动触达的检查按顺序为 `fmt`、`fmt-check`、`test`、`clippy`、`doc`、`generated`。`i18n` 与 `.NET` 检查不受影响，因为不改命令输出、桌面文案或 C# 绑定。`generated` 会重新生成策略注册表，若本机存在真实语料还会重写对应 `SCORE.md`，需要一并提交。最终在提交前运行完整 `cargo ci check`。

## Out of scope

- 新增 `isobmff-basic` 与 `matroska-basic` 视频容器策略，另见 `todo/plan-isobmff-basic/README.md`。
- 不解析任何格式的内部结构，只增加已注册策略的内容签名识别。
- 不改 manifest、storage 布局、wire 协议、CLI 参数、用户可见文案和 C ABI。
- 不改 `dev/chunker-harness/src/baseline.rs` 的冻结基准定义。
- 不在本计划里为压缩媒体新增真实语料或调参循环，阈值先按本计划的常量落地。

## Revisions

| Date       | Base    | What changed                                                                                             |
| ---------- | ------- | -------------------------------------------------------------------------------------------------------- |
| 2026-12-18 | c05e8bd | 基线从 `cf2704c` 更新到 `c05e8bd`；中间提交只触及 tree、sync、changelog 与无关文档，计划步骤仍可原样执行 |

## Open questions
