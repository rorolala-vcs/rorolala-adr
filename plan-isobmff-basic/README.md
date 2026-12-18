---
base-commit: cf2704c
date: 2026-12-18
work-on: wip/isobmff-basic
---

# 为 MP4/MOV 与 Matroska/WebM 增加容器分块策略

## Goal

新增两个按容器边界切分的策略：`isobmff-basic` 认领 `mp4`、`m4v`、`mov`，`matroska-basic` 认领 `mkv`、`webm`。两者按顶层 box 或 Segment 子元素的边界切分，超过阈值的大 `mdat` 与 `Cluster` 载荷内部用大参数 `Cdc` 切分，避免超大单对象并保留未改动载荷块的复用。策略必须在真实语料上通过 harness 测量，达到或超过最佳通用基准后才认领扩展名。

## Decisions

| Decision       | Value                                                                                                                                                    | Why                                                                   |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| 策略名与扩展名 | `isobmff-basic` 对应 `mp4`、`m4v`、`mov`；`matroska-basic` 对应 `mkv`、`webm`                                                                            | 用户确定的注册名与容器范围；初始 `EXTENSIONS = &[]`，得分达标后才填写 |
| 解析范围       | ISO BMFF 解析顶层 box；Matroska 解析 EBML 头与 Segment 的直接子元素，不下钻到轨道或帧                                                                    | 顶层边界已经隔离元数据与媒体载荷；不实现编解码与帧表解析              |
| 大载荷切法     | 载荷长度超过 `4 MiB` 的 `mdat` 与 `Cluster` 用 `Cdc { min: 256 KiB, average: 1 MiB, max: 4 MiB }` 切分，容器头并入第一个块；其余 box 或元素整块作为 span | 保留容器边界，同时避免数 GiB 单对象，并在裁剪或插入后保留尾段块       |
| 畸形输入       | 尺寸越界、截断、未知长度或解析失败返回 `Whole`                                                                                                           | 总是正确的答案；错误边界不能接受                                      |
| 依赖           | 先完成 `todo/plan-chunking-fallback/README.md` 的 S1（FastCDC）与 S3（`Policy::recognizes`）                                                             | 本计划使用归一化 `Cdc` 与内容签名接口                                 |
| 语料           | 只接受真实工具写出的版本链，按 `create-chunking-policy` 的五个 pattern 组织                                                                              | 合成夹具只覆盖解析器单元测试，不替代 `SCORE.md` 的测量                |

## Steps

### S1. 建立两个策略占位与语料骨架

- **Files**: 新建 `modules/chunking/src/policies/isobmff_basic.rs`、`modules/chunking/src/policies/matroska_basic.rs`；新建 `modules/chunking/corpus/isobmff-basic/policy.toml`、`modules/chunking/corpus/matroska-basic/policy.toml` 与各自五个 pattern 目录及中文 `__TODO.md`；生成后的 `modules/chunking/src/policies/mod.rs` 与 `modules/chunking/src/registry.rs`
- **Change**: 两个策略文件只声明 `IsobmffBasic` 与 `MatroskaBasic` 类型、`Chunker::split` 返回 `Whole.split(content)`、`Policy::NAME` 与空 `EXTENSIONS`，同时实现 `Policy::recognizes` 暂返 `false`。`policy.toml` 写 `name`、`format`、`made-with` 与五个 pattern 名。`__TODO.md` 用中文说明五个 pattern 的用途、`000.<ext>` 连续编号、一个 lane 一个容器、`shared-asset` 至少两条 lane 且首版同体、只放真实文件、版本文件不入 git、完成后通知。
- **Verify**: `cargo build -p rorolala-chunking`
- **Status**: pending

### S2. 校验用户提供的真实语料

- **Files**: 只读 `modules/chunking/corpus/isobmff-basic/` 与 `modules/chunking/corpus/matroska-basic/` 下的版本文件
- **Change**: 运行结构校验，逐个检查 pattern 目录有版本、编号从 `000` 连续无缺口、一个 lane 只有一种容器、`shared-asset` 至少两条 lane 且首版字节相同、文件真实扩展名与格式签名匹配、目录内没有说明文件或隐藏文件。全部通过后删除两个 `__TODO.md`；任何一项失败就报告具体路径并停止，不编写 splitter。
- **Verify**: `cargo dev chunker --check`
- **Status**: pending

### S3. 实现 `isobmff-basic` 解析器

- **Files**: `modules/chunking/src/policies/isobmff_basic.rs` 与同文件 `#[cfg(test)]` 模块
- **Change**: 从 `0` 开始读取顶层 box，支持 32 位 size、`size == 1` 后的 64 位 largesize、`size == 0` 到内容末尾；size 小于 8 或越过内容末尾、或 `uuid` 类型头部不完整时返回 `Whole`。`ftyp`、`moov`、`moof` 及其他非 `mdat` box 作为整块 span；`mdat` 载荷超过 `4 MiB` 时用 `Cdc::new(256 * 1024, 1024 * 1024, 4 * 1024 * 1024)` 切载荷，box 头并入第一个块，其余块按内容切点覆盖，最终经 `crate::spans::covering` 输出覆盖全部字节的 ranges。`recognizes` 检查内容开头是否是可解析的顶层 box 且首个类型属于 `ftyp`、`moov`、`mdat`、`free`、`skip`、`wide`。测试用合成文档验证组装回原字节、确定性、修改一个 box 不改其他 box、超过阈值的 `mdat` 被切成多块、畸形或截断输入返回 `Whole`。
- **Verify**: `cargo test -p rorolala-chunking policies::isobmff_basic`
- **Status**: pending

### S4. 实现 `matroska-basic` 解析器

- **Files**: `modules/chunking/src/policies/matroska_basic.rs` 与同文件 `#[cfg(test)]` 模块
- **Change**: 实现 EBML 变长整数读取（ID 最多 4 字节，size 最多 8 字节），解析顶层 EBML 头元素与 Segment；Segment size 全 1 时视为到内容末尾，其他未知长度、越界或截断返回 `Whole`。只下钻 Segment 一级，把 `Info`、`Tracks`、`Cues`、`Attachments`、`Chapters`、`Tags` 及未知子元素作为整块 span；`Cluster` 载荷不超过 `4 MiB` 时整块，超过时用 `Cdc::new(256 * 1024, 1024 * 1024, 4 * 1024 * 1024)` 切载荷并把元素头并入第一个块，结果经 `crate::spans::covering` 覆盖全部字节。`recognizes` 检查开头四字节是否为 EBML 魔数 `1A 45 DF A3`。测试用合成 EBML 文档验证覆盖、确定性、修改元数据元素保留 Cluster 块、大 Cluster 分块、未知长度与畸形输入返回 `Whole`。
- **Verify**: `cargo test -p rorolala-chunking policies::matroska_basic`
- **Status**: pending

### S5. 用 harness 测量并迭代两个策略

- **Files**: `modules/chunking/src/policies/isobmff_basic.rs`、`modules/chunking/src/policies/matroska_basic.rs` 与生成后的 `modules/chunking/corpus/isobmff-basic/SCORE.md`、`modules/chunking/corpus/matroska-basic/SCORE.md`
- **Change**: 运行 harness 的普通模式与 `--store` 模式，记录每个 pattern 与汇总分数，对照九个冻结基准。若策略输给最佳基准，调整容器 span 分组、大载荷阈值或 `Cdc` 参数并复测；每轮向用户报告分数和差距，直到分数不再明显变化或用户要求停止。不修改 `dev/chunker-harness/src/baseline.rs`。
- **Verify**: `cargo dev chunker --store`
- **Status**: pending

### S6. 按分数决定是否认领扩展名并生成记录

- **Files**: 两个策略文件的 `EXTENSIONS`、`modules/chunking/src/registry.rs`、两个语料目录的 `SCORE.md`
- **Change**: 策略得分达到或超过最佳通用基准时，把 `EXTENSIONS` 写成用户确定的容器数组；低于基准时保持 `&[]` 并只按名字可用。重新构建让注册表更新，再运行 `--score` 生成 `SCORE.md`。只提交策略源文件、生成的 `policies/mod.rs` 与 `registry.rs`、两个 `policy.toml` 与两个 `SCORE.md`，不提交版本文件。
- **Verify**: `cargo dev chunker --score`
- **Status**: pending

### S7. 更新策略文档列表

- **Files**: `book/vcs-knowledge/chunk.md` 与 `book/vcs-knowledge/storage.md` 的策略列表段落
- **Change**: 把实际认领成功的策略补进文档列表；未达标的策略即使不认领也写明可以按名字使用。不要改写 `plan-chunking-fallback` 负责的选择顺序说明。
- **Verify**: `python .agents/skills/write-documents/scripts/check_symbols.py book/vcs-knowledge/chunk.md book/vcs-knowledge/storage.md`
- **Status**: pending

### S8. 记录 changelog 并跑门禁

- **Files**: `dev/CHANGELOG-DETAILS.md` 与生成的 `CHANGELOG.md`
- **Change**: 加载 `changelog-entry` 技能记录新增策略；提交前运行完整 `cargo ci check`。`generated` 步骤会重新生成策略注册表与 `SCORE.md`，只有提交后才会通过。
- **Verify**: `cargo ci check`
- **Status**: pending

## Verification

本计划触达 `modules/chunking` 与 `book`，先运行两个策略的单元测试与 `cargo dev chunker --store`，提交前运行完整 `cargo ci check`。`generated` 会在提交后重新生成注册表与 `SCORE.md` 并与此提交比较。`i18n` 与 `.NET` 检查不受影响，因为不新增命令输出、桌面文案或 C# 绑定。

## Out of scope

- 通用回退、FastCDC、文本识别与传输路径内容识别，见 `todo/plan-chunking-fallback/README.md`。
- 解析 MP4 的 sample table、GOP 或编解码帧边界；本计划只处理顶层 box 与 Segment 子元素。
- 新增除 `isobmff-basic` 与 `matroska-basic` 外的格式策略。
- 修改 storage manifest、wire 协议、CLI 参数与用户可见文案。

## Revisions

| Date | Base | What changed |
| ---- | ---- | ------------ |

## Open questions

- 真实视频语料尚未提供：需要把由真实工具写出的版本链放到 `modules/chunking/corpus/isobmff-basic/` 与 `modules/chunking/corpus/matroska-basic/` 下的 `big-file`、`in-place-edit`、`metadata-only`、`full-rewrite`、`shared-asset` 五个 pattern 目录中，文件名为从 `000` 开始连续编号的 `<ext>` 容器文件；`shared-asset` 至少两条 lane 且首版同体。语料齐全并通过 S2 校验前不编写 splitter，也不认领扩展名。
- 两个语料的 `policy.toml` 中 `made-with` 需要写出语料的工具名称与版本，以及每条版本链做过哪些编辑；用户提供前无法填写该字段。
