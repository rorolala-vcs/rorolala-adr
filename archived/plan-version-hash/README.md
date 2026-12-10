---
base-commit: b832acf
date: 2026-12-07
work-on: wip/version-hash
---

# 版本哈希作为读写身份：status 默认显示、bring --join 接受

## Goal

`rola status <FILE>` 和 `rola vcs-index lookback` 的哈希列改画版本哈希；加 `--show-variant-hash` 时在版本哈希左侧再画一列 7 位变体哈希。`rola status <FILE> --json` 和 `rola vcs-index lookback --json` 增加 `version_hashes` 映射，让脚本读到与显示相同的完整版本哈希。`rola bring <HASH> --join <FILE>` 同时接受变体哈希和版本哈希，完整哈希和短头都可以；版本哈希解析为它指向的变体，报告里写解析后的变体哈希。消息、合并规则和现有退出码不变。

## Decisions

| Decision              | Value                                                                                                                                                                     | Why                                        |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| 分支                  | `wip/version-hash`，从 `main` 的 `b832acf` 起                                                                                                                             | 用户确认按推荐；变体图修复已在 `b832acf`   |
| 默认哈希列            | 版本哈希                                                                                                                                                                  | 用户要求读写都以版本哈希为身份             |
| `--show-variant-hash` | `status` 和 `vcs-index lookback` 都加                                                                                                                                     | 用户确认两边一致                           |
| 变体列位置            | 版本哈希列的左侧，7 位，和哈希列同色                                                                                                                                      | 用户要求“左侧添加一列”                     |
| JSON                  | `ResultVcsIndexLookback` 增加 `version_hashes`，版本号到完整哈希的映射，随 `--json` 输出                                                                                  | 用户确认；脚本要读到显示值                 |
| 行到版本哈希          | 链上的行用 `version_hashes[level.number]`；合并进来的行用该 level 的版本哈希；未并入行用 `BasedVariant.version`；最早一行用 `version_hashes[0]`；未记录工作行用 `???????` | 图按 variant 建行，版本哈希由 level 提供   |
| `bring` 输入          | 完整或短哈希；短哈希在版本和变体两类里解析；版本哈希解析为 `Version::variant()`                                                                                           | 用户确认完整和短版本哈希都接受             |
| `bring` 报告          | 写解析后的变体哈希，不写输入词                                                                                                                                            | 合入记录持有的是变体；版本哈希只是命名方式 |
| `tree-merge`          | 同一个 `BringVariantRequest`，所以版本哈希在树变体合并里也接受                                                                                                            | 解析在库的一个入口，不另加 flag            |
| 退出码                | 不新增，沿用 `EC_ERR_BRING` 和 `EC_ERR_BRING_ARGUMENT`                                                                                                                    | 失败种类没有增加                           |
| 工作区式 `status`     | 没有 TARGET 时不画链，`--show-variant-hash` 无效果                                                                                                                        | 只有链的绘制有哈希列                       |
| 范围                  | 不改 Desktop 的 Version Graph；它已经用版本哈希                                                                                                                           | 用户只要求 CLI                             |

## User-facing text

`status.help` 和 `vcs_index_lookback.help` 的 flag 行：

```text
(--show-variant-hash) "Show each row's variant hash in a column left of its version hash"
(--show-variant-hash) "在每行的版本哈希左侧显示一列变体哈希"
```

`status.complete.show_variant_hash` 和 `vcs_index_lookback.complete.show_variant_hash`：

```yaml
en: "Show the variant hash left of the version hash"
zh-CN: "在版本哈希左侧显示变体哈希"
```

`bring.help` 的变体用法和说明；`<REF>` 与树的两行不变：

```yaml
en: |
  {bring} <HASH> --join <FILE>
  (--join <FILE>) "Name the file a brought-in variant is to be merged into"
  "HASH is a variant hash or a version hash; a version hash names the variant it points at"
zh-CN: |
  {bring} <HASH> --join <本地文件>
  (--join <本地文件>) "为带入的变体指定待合入的文件"
  "HASH 是变体哈希或版本哈希；版本哈希会指向它所指的变体"
```

`bring.err_join_hash`：

```yaml
en: "what was named is no variant or version hash"
zh-CN: "给出的不是变体哈希或版本哈希"
```

`bring.err_join_help`：

```yaml
en: "Name the variant's hash, or the hash of a version that points at it, then record the file with `rola track` to merge it in"
zh-CN: "请给出变体的哈希，或指向该变体的版本哈希，再用 `rola track` 记录该文件以完成合入"
```

`bring.joined` 的句子不变，`%{variant}` 现在是解析后的变体哈希。

## Steps

### S1. 把版本的完整哈希带进 lookback 结果和 JSON

- **Files**: `app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:328-365`（`from_object`）、`:428-455`（`ResultVcsIndexLookback`）、`:692-784`（`probe_status_file`）、`:786-`（测试）
- **Change**:
  - `ResultVcsIndexLookback` 增加 `pub(crate) version_hashes: HashMap<u64, String>`，doc 说明是版本号到完整版本哈希的映射，随 `--json` 输出。
  - `from_object` 把 `read_chain` 返回的 `lookback.version_hashes` 放进结果；`Lookback.version_hashes` 已在 `modules/vcs/src/lookback.rs:88-92` 存在。
  - `probe_status_file` 为 level 3、2、1 和版本 0 写伪造的 7 位版本哈希；`BasedVariant` 的 `version` 已经是真实形状。
  - `cmd_status.rs` 的 `lookback_of` 和 `unjoined_of` 走 `from_object`，所以 `status <FILE> --json` 和 `vcs-index lookback --json` 都得到映射；`ResultStatusUnjoined.chain` 仍然是 `#[serde(skip)]`，未并入列表本身已有 `version_hash` 和 `variant_hash`。
- **Verify**: `cargo test -p rola`
- **Status**: done 2026-12-07

### S2. 给两个绘制命令加共享的 `--show-variant-hash`

- **Files**: `app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:51-173`（ARG、`ResLookback`、`asked`）、`:253-281`（`vcs_index_lookback` handler）、`:200-235`（completion）、`app/cli/rola/src/cmd_status.rs:82-190`（ARG、pick、completion、`asked` 调用）、`app/cli/rola/src/graph.rs:27-61`（`Options`）、`app/cli/rola/i18n/cmd_status.yml`、`app/cli/rola/i18n/cmd_vcs_index.yml:240-270`
- **Change**:
  - 在 `cmd_vcs_index_lookback.rs` 定义 `ARG_SHOW_VARIANT_HASH: PickerArg<Flag> = arg![show_variant_hash: Flag]`，和 `ARG_SHOW_UNJOINED_VARIANTS` 并排。
  - `ResLookback` 增加 `variant_hash: bool`，默认为 false；增加 `variant_hash()` getter。`asked` 增加 `show_variant_hash: Flag` 并设置它；`status` 和 `vcs_index_lookback` 的 handler 都 pick 这个 flag 并传进 `asked`。
  - `status` 的 `asked_status(no_hint)` 不变；这个 flag 是两条命令共同的绘制开关。
  - `graph::Options` 增加 `variant_hash: bool`，`Default` 为 false，`Options::of` 读 `lookback.variant_hash()`。
  - 两条命令的 `complete_*` 在 typing flag 时提供 `show_variant_hash` 的说明；两份 help 加 `--show-variant-hash` 行。i18n 键见 `## User-facing text`。
- **Verify**: `cargo ci i18n`; `cargo test -p rola`
- **Status**: done 2026-12-07

### S3. 默认画版本哈希，按 flag 在左侧加变体哈希列

- **Files**: `app/cli/rola/src/graph.rs:24-25`（`HASH`）、`:97-119`（`Row`）、`:121-228`（`rows`、`variant_row`）、`:819-925`（`render_row`）、`:1043-`（测试）、`app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:692-784`（probe 的版本哈希）
- **Change**:
  - `Row` 保留 `hash` 为变体哈希，供 `lanes`、`join`、`base` 和 source capsule 使用；`label` 改成 7 位版本哈希；增加 `variant_label` 为 7 位变体哈希。未记录工作行的 `label` 和 `variant_label` 都是 `???????`。
  - `variant_row` 增加版本哈希参数：链上的行传 `version_hashes[level.number]`；合并行传该 level 的版本哈希；未并入行传 `BasedVariant.version`；`first` 行传 `version_hashes[0]`；没有版本哈希时写 `???????`。
  - `render_row`：默认从第 0 列写版本 `label`，lane 从 `HASH + 1` 开始；`options.variant_hash` 为真时，第 0 列写 `variant_label`，版本 `label` 写到 `HASH + 1`，lane 从 `HASH * 2 + 2` 开始。source、creator、message 的起点继续由 `start + width` 推出。
  - `graph.rs` 顶部文档从“one row per variant: a seven character variant hash”改成“version hash, and the variant hash beside it when asked”；`HASH` 的 doc 改成版本或变体哈希的 7 列。
  - 测试：
    - `chain` helper 填 `version_hashes`，每个 level 一个 7 位测试版本哈希；现有期望行从变体哈希换成版本哈希。
    - 增加 `variant_hash: true` 的用例，断言左侧是变体哈希、右侧是版本哈希，lane 向右移。
    - 覆盖未并入行、合并行、`first` 行和未记录行的版本哈希来源。
- **Verify**: `cargo test -p rola`
- **Status**: done 2026-12-07

### S4. 让 `BringVariantRequest` 接受版本哈希并报告解析后的变体

- **Files**: `src/write/bring.rs:374-398`（`BringVariantRequest.variant`）、`:423-431`（`BringInput.variant`）、`:505-540`（`variant` 的解析入口）、`:752-761`（`HashMiss`）、`:767-775`（`VariantReport`）、`:783-824`（`VariantRefusal`）、`:826-855`（`From`）、`:921-967`（`resolve_variant`、`variant_keys`）、`:2942-3034`（测试）
- **Change**:
  - `resolve_variant` 接受完整哈希和短头。完整哈希读取对象以判断种类：`VCSIndexObject::Variant` 返回该 key；`VCSIndexObject::Version` 返回 `Key::new(*version.variant())`；其他或读不到的对象是 `HashMiss::Unknown`。短头在版本和变体两类 key 里解析，仍用 `ShortHash`，多个匹配是 `HashMiss::Ambiguous`。
  - `variant_keys` 改为 `chain_keys`，过滤 `VCSIndexObject::Variant | VCSIndexObject::Version`；doc 和 `HashMiss` 的 “variant” 改成 “variant or version”。
  - `VariantReport.variant` 写 `variant_key.hex()`，即解析后的变体哈希；doc 从“as the run named it”改成“by its hash”。
  - `BringVariantRequest.variant` 和 `BringInput.variant` 的 doc 改成“variant or version”；`VariantRefusal::NotAVariantHash` 的 doc 和 `From<VariantRefusal>` 的 `WriteError` 文案改成 “variant or version”。枚举名保持不变。
  - 测试：在 `a_variant_is_brought_in_beside_its_file` 的 fixture 里用 `second.compute_blake3().hex()` 作为版本哈希，给一个新的目标文件构造请求，断言成功且 `report.variant == second.variant.hex()`；再加一个短版本哈希的请求，断言同样的变体哈希。保留现有变体哈希请求的用例。
- **Verify**: `cargo test -p librorolala`
- **Status**: done 2026-12-07

### S5. 更新 `bring` 的 CLI 帮助、completion 和错误文案

- **Files**: `app/cli/rola/src/cmd_bring.rs:1-11`（doc）、`:112-140`（`complete_bring`）、`app/cli/rola/i18n/cmd_bring.yml:3-30`（help）、`:55-57`（`err_join_hash`）、`:51-53`（`err_join_help`）
- **Change**:
  - `complete_bring` 的变体模式从 `IndexObject::Variant` 改成 `IndexObject::Chain`，`complete.rs:352-382` 已经定义 Chain 为 Version 或 Variant。
  - `cmd_bring` 的模块 doc 和 `complete_bring` 的 doc 从“variant the index holds”改成“variant or version the index holds”。
  - help 用 `HASH` 替换 `VARIANT_HASH`，加 `## User-facing text` 里的说明；`err_join_hash` 和 `err_join_help` 用最终文案。
  - `bring.joined` 的句子不改；`%{variant}` 来自 S4 的解析后变体哈希。
- **Verify**: `cargo ci i18n`; `cargo test -p rola`
- **Status**: done 2026-12-07

### S6. 补 CLI 集成测试

- **Files**: `tests/cli/src/main.rs:2280-2311`（`lookback`）、`:2313-2410`（`merging`）、`:2496-2595`（`shared_history`）、`tests/layout-remote/src/main.rs:1956-1981`（可选）
- **Change**:
  - `lookback`：记录一个文件后，从 `status <FILE> --json` 读 `version_hashes` 和 `levels[].variant.hash`；断言默认 `status <FILE>` 含 7 位版本哈希；`status <FILE> --show-variant-hash` 中变体哈希在版本哈希左侧；`vcs-index lookback <VERSION> --show-variant-hash` 也断言两列。图的具体列序由 S3 的单元测试保证，集成测试只检查两条命令都接受 flag 并画出两列。
  - `merging` 或新的同构 fixture：用 `vcs-index write-variant` 写变体，再用 `vcs-index write-version` 写版本；`bring <VERSION> --join <file>` 成功，`bring <SHORT_VERSION_HEAD> --join <另一个目标>` 成功；`joined` 输出里的变体是解析后的变体哈希。两个 `--join` 用不同的目标，避免 `AlreadyMerging`。
  - `tests/layout-remote` 的离线 join 可以改用版本哈希，证明 Vault 侧行为一致；如果时间不够，至少保留现有变体哈希用例并在计划完成时说明。
- **Verify**: `cargo ci integration-test`
- **Status**: done 2026-12-07

### S7. 记录 changelog

- **Files**: `dev/CHANGELOG-DETAILS.md`、`CHANGELOG.md`（通过 `cargo changelog`）
- **Change**: 加载 `changelog-entry` skill，添加一条 `feature`，scope `["app", "rola"]`：`status` 和 `vcs-index lookback` 默认显示版本哈希，`--show-variant-hash` 加变体列，`--json` 增加 `version_hashes`；`bring --join` 接受变体和版本哈希并把版本解析为变体。正文同时说明 C ABI 的 `BringVariantRequest` 也接受版本哈希。
- **Verify**: `cargo changelog` 的提示和 `changelog-entry` 的检查
- **Status**: done 2026-12-07

## Verification

按顺序跑：

1. `cargo fmt --all`，然后 `cargo ci fmt-check`。
2. `cargo ci i18n`，确认两份 help、两份 completion 和 `bring` 错误文案在 `en` 和 `zh-CN` 都存在。
3. `cargo test -p rola`，覆盖 `graph`、`cmd_vcs_index_lookback`、`cmd_status` 和 `cmd_bring` 的单元测试。
4. `cargo test -p librorolala`，覆盖 `src/write/bring.rs` 的版本哈希解析和报告。
5. `cargo ci clippy`。
6. `cargo ci doc`，因为 `ResultVcsIndexLookback`、`BringVariantRequest`、`VariantReport` 和 `HashMiss` 的公开文档改了。
7. `cargo ci generated`，因为 `BringInput.variant` 的 FFI 字段文档会进入生成的 C 头文件。
8. `cargo ci integration-test`。变体图的 desktop-host 修复已在 `b832acf`，套件应全绿；新增的 `tests/cli` 用例覆盖 `status` 和 `bring --join`。
9. `cargo dev export-cli`，把 `build/bin` 更新到本轮改动。

`cargo ci dotnet-lint` 和 `cargo ci dotnet-check` 不适用：这次没有 C# 改动。

## Out of scope

- Desktop 的 Version Graph 和 `CompatChain.cs`。它已经用版本哈希，`b832acf` 已修好变体排序。
- 其他命令的默认哈希输出。`vcs-index ls-versions` 已经有 `VERSION` 和 `VARIANT` 两列；`ls-variants` 是变体清单，不在这次范围。
- 新的退出码、新的命令或新的 flag，除了已定的 `--show-variant-hash`。
- `bring` 的条目形式 `<REF> [TO]` 不变；`--tree-merge` 走同一个变体请求，因此也接受版本哈希。
- `status` 没有 TARGET 时的 Workspace 视图；flag 在那里无效果。
- `--format` 模板的新字段；新的 JSON 字段是 `version_hashes`。
- 7 位哈希长度、颜色和列宽；沿用现有规则。
- 合并的内容和 `AlreadyMerging`、`OffChain` 等语义。

## Revisions

| Date | Base | What changed |
| ---- | ---- | ------------ |

## Open questions
