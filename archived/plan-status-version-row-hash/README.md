---
base-commit: 63e3062
date: 2026-12-16
work-on: fix/status-version-row-hash
---

# status 版本行显示基础版本哈希

## Goal

修复 `rola status` 与 `rola vcs-index lookback` 终端绘图中 spine 行的版本哈希错位。完成后，spine 行显示该变体产出的版本哈希 `version_hashes[level.number + 1]`，顶部行显示最高版本哈希，`first` 行仍显示版本 0；merged 变体行保留其基础版本哈希，`--json` 输出结构不变。

## Decisions

| Decision                | Value                                                                                                                                                                                              | Why                                                                                                                      |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `LevelView.number` 含义 | 继续表示该 level 基于的版本号，`level.number + 1` 是该 spine 变体产出的版本号                                                                                                                      | 与 `gather` 的 `top - 1 - at` 和 `modules/status/src/graph.rs::versions_of` 一致                                         |
| 字段名                  | 保留 `number`，只修正 `LevelView.number` 文档                                                                                                                                                      | 回答 issue #12 的开放问题 2；重命名会改变 `vcs-index lookback --json` 的 `levels[].number` 字段                          |
| spine 行哈希            | 使用 `result.version_hashes.get(&level.number.saturating_add(1))`                                                                                                                                  | 行属于变体产出的版本，不是它基于的版本                                                                                   |
| merged 行哈希           | 保持 `result.version_hashes.get(&level.number)`                                                                                                                                                    | 回答 issue #12 的开放问题 1；merged 变体不在链上产出新版本，基础版本哈希与 unjoined 行的 `BasedVariant.version` 含义一致 |
| `first` 行              | 保持 `version_hashes.get(&0)`                                                                                                                                                                      | 最旧版本由基于 root 的 `first` 变体产出                                                                                  |
| origin 标记             | 保持 `produced.insert(number.saturating_add(1), rows.len() + group.len())`                                                                                                                         | 该映射已经以产出版本号为键                                                                                               |
| 测试                    | 修正 `app/cli/rola/src/graph.rs::tests::chain` 的 `version_hashes` 构造，使 level 映射到产出编号；更新现有断言；新增使用真实 `Lookback` 的测试，断言顶部行前缀等于 `version_hashes[top]` 的前 7 位 | 旧 helper 直接按 `level.number` 生成版本哈希，编码了同一 bug                                                             |

## Steps

### S1. `graph.rs::rows` 的 spine 行改用产出版本哈希，并修正 `LevelView.number` 文档

- **Files**: `app/cli/rola/src/graph.rs:170-205`，`modules/vcs/src/lookback.rs:55-57`
- **Change**: 在 `app/cli/rola/src/graph.rs::rows` 中，merged 变体所在分支继续用 `result.version_hashes.get(&level.number).map_or("", String::as_str)` 作为 `variant_row(merged, version, ...)` 的版本哈希；spine 变体所在分支把 `version_hashes.get(&level.number)` 改为 `version_hashes.get(&level.number.saturating_add(1))`。保留 `produced.insert(number.saturating_add(1), rows.len() + group.len());`、`first` 行查找 `version_hashes.get(&0)` 与 `unjoined` 行的 `unjoined.version`。在 spine 查找处补一行注释，说明 level 的 `number` 是变体基于的版本，变体产出的版本是 `number + 1`。在 `modules/vcs/src/lookback.rs` 把 `LevelView.number` 的文档从 `The number of the version this level stands for.` 改为说明它是该 level 基于的版本号，spine 变体产出的版本编号为 `number + 1`。
- **Verify**: `cargo test -p rola --all-features graph`
- **Status**: done 2026-12-16

### S2. 修正 `chain` 测试 helper 并更新现有期望

- **Files**: `app/cli/rola/src/graph.rs:1130-1145` 的 `chain` helper，以及 `app/cli/rola/src/graph.rs:1172-1428` 的现有断言
- **Change**: 把 `chain` helper 中按 `level.number` 生成 `version_hashes` 的代码改为按版本号 `0..=top` 生成，其中 `top` 是 `levels` 中 `level.number + 1` 与 `first` 存在时的 `0` 的最大值：
  `let top = levels.iter().map(|level| level.number.saturating_add(1)).chain(first.as_ref().map(|_| 0)).max().unwrap_or(0);`
  `let version_hashes = (0..=top).map(|version| (version, format!("{:07x}", 0x0100_0000 + version))).collect();`
  然后更新现有断言中的 7 字符版本标签：每个 spine 行的标签变为 `level.number + 1` 对应的哈希，在此 helper 下比原标签大 1，例如单个 `level(1)` 期望 `1000002`；levels 为 2、1 时 spine 行期望 `1000003` 与 `1000002`；levels 为 4、3、2、1、0 且有 `first` 时 spine 标签为 `1000005` 到 `1000001`，`first` 行仍为 `1000000`。merged 行继续使用 `version_hashes[level.number]`，其标签不变；unjoined 行使用各自 `BasedVariant.version` 字符串，其标签不变。
- **Verify**: `cargo test -p rola --all-features graph`
- **Status**: done 2026-12-16

### S3. 增加基于真实 `Lookback` 的顶部版本哈希测试

- **Files**: `app/cli/rola/src/graph.rs:1420-1430` 附近，`mod tests` 中新增 `a_real_chain_top_row_names_the_top_version`
- **Change**: 在 `app/cli/rola/src/graph.rs` 的 `mod tests` 新增 `#[test] fn a_real_chain_top_row_names_the_top_version()`。用 `librorolala::vcs::{ComputeBlake3, Creator, Message, VCSIndex, Version, read_chain}` 在临时目录创建两版本链：`VCSIndex::create(dir.clone())`，用 `tokio::runtime::Runtime::new()` 写入 `Creator::try_from("me")`、`Message::try_from("did")`、`Version::root()`、第一个变体与其版本、第二个变体与其版本；用 `read_chain(&index, &runtime, &second_version_key, None)` 得到 `Lookback`。用该 `Lookback` 的 `levels`、`top`、`origin`、`first`、`version_hashes` 构造 `ResultVcsIndexLookback`，其余字段设为 `unjoined: Vec::new()`、`standing: None`、`local: None`、`owner: None`、`sources: Vec::new()`、`refs: Vec::new()`。取 `let top = *result.version_hashes.keys().max().unwrap();`，断言 `shown(&result)[0].starts_with(short_hash(&result.version_hashes[&top]))`，且最后一行以 `short_hash(&result.version_hashes[&0])` 开头，顶部标签与版本 0 标签不同。结束后用 `let _ = std::fs::remove_dir_all(dir);` 清理目录。
- **Verify**: `cargo test -p rola --all-features graph`
- **Status**: done 2026-12-16

## Verification

按 `cargo ci check` 的顺序，本次改动会到达这些步骤：

- `cargo ci fmt` 与 `cargo ci fmt-check`：格式化 `graph.rs` 与 `lookback.rs`。
- `cargo ci test`：运行 `cargo test -p rola --all-features` 与 `cargo test -p rorolala-vcs --all-features`，确认绘图测试、真实 `Lookback` 测试与 `lookback` 模块测试通过。
- `cargo ci clippy`：检查 `rows` 的新查找与测试 helper。
- `cargo ci doc`：确认 `LevelView.number` 的文档更新与 intra-doc link 通过。

不运行 `cargo ci i18n`，因为没有运行时文案变化；不运行 `cargo ci generated`，因为没有公共字段改名或生成文件变化；不运行 `dotnet-lint` 与 `dotnet-check`，因为没有 C# 改动。完整 gate 中的 `cargo ci integration-test` 会运行 `tests/cli` 等真实程序测试，但本次修复由 `graph.rs` 单元测试直接证明。

## Out of scope

- 不把 `LevelView.number` 改名为 `base`，不改变 `vcs-index lookback --json` 的字段名。
- 不改变 `modules/vcs/src/lookback.rs::gather` 的编号规则。
- 不改变 `modules/status/src/graph.rs::versions_of` 或 Desktop `VersionGraph` 的计算。
- 不改变 merged 与 unjoined 变体行的版本哈希规则。
- 不新增命令行 flag 或文案。

## Revisions

| Date       | Base    | What changed                              |
| ---------- | ------- | ----------------------------------------- |
| 2026-12-16 | 63e3062 | 初版，根据 issue #12 与用户确认的决定编写 |

## Open questions
