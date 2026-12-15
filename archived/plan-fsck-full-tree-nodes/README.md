---
base-commit: 63e3062
date: 2026-12-16
work-on: fix/fsck-full-tree-nodes
---

# fsck --full 把树节点报为缺失

## Goal

修复 `rola fsck --full` 将 `list_all_keys` 列出的树节点 key 交给只处理 content 的 `read_content`，导致健康仓库把每个 RLTN 节点都报成缺失的问题。完成后，全量检查对树节点调用 `read_tree` 并按 key 校验字节，包含 loose 与 packed 树节点的仓库报告干净；`read_content` 保持 content-only，`storage extract-file` 行为不变。

## Decisions

| Decision               | Value                                                                                                              | Why                                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| 修复范围               | 只改 `RorolalaStorage::fsck` 的 `options.full` 分支                                                                | `list_all_keys` 已包含 `TREE_DIR` 与 `PackKind::TreeIndex`，缺口在全量检查选择的读取函数               |
| 读取分派               | 每个 key 先 `holds_tree(&key)`，为真调用 `read_tree(&key)`，否则调用 `read_content(&key)`                          | 与 `holds_content` 的顺序一致，同时覆盖 loose 与 pack 中的树节点                                       |
| 错误映射               | 结果统一按 `NotFound -> missing`、`Corrupt -> corrupt`、`Malformed -> malformed` 处理，其它 `Err` 直接返回         | 损坏或缺字节的树节点走与 content 相同的报告通道                                                        |
| `read_content`         | 保持 content-only，不改为接受树节点                                                                                | 回答 issue #22 的开放问题 1；`TransferableBackend::content` 与 `extract_content` 继续以 content 为契约 |
| `storage extract-file` | 本次不扩展为提取树节点，`ls-storaged` 文案不改                                                                     | 回答 issue #22 的开放问题 2；修复 fsck 不需要改变命令行为，留作独立改动                                |
| 测试                   | 在 fsck 测试模块写一个树节点并运行 `FsckOptions { full: true }`，断言 `report.is_clean()` 且 `checked_objects > 0` | 直接覆盖 issue 报告中 19 个 RLTN key 被误报的场景                                                      |

## Steps

### S1. 全量检查按 key 所属区域选择 `read_tree` 或 `read_content`

- **Files**: `modules/storage/src/protocols/rorolala/fsck.rs:26-28`，`modules/storage/src/protocols/rorolala/fsck.rs:100-127`，`modules/storage/src/fsck.rs:47-55`
- **Change**: 在 `fsck` 的 `if options.full` 循环中，把 `match self.read_content(&key).await` 改为先判断 `self.holds_tree(&key).await?`：为真时用 `self.read_tree(&key).await.map(|_| ())`，为假时用 `self.read_content(&key).await.map(|_| ())`，再把结果交给现有 `match` 分支。`holds_tree` 返回的 `Err` 用 `?` 返回，与其它存储读取失败一致。保留 `spoken` 集合与 `report.checked_objects += 1` 的位置不变。更新 `fsck` 方法文档，说明全量检查会按存储区域读取 key，树节点用 `read_tree`；更新 `FsckReport::missing`、`corrupt`、`malformed` 的文档，把 `contents` 改为 `keys`，因为这三项也记录树节点检查结果。
- **Verify**: `cargo test -p rorolala-storage --all-features fsck`
- **Status**: done 2026-12-16

### S2. 增加树节点的全量 fsck 回归测试

- **Files**: `modules/storage/src/protocols/rorolala/fsck.rs:160-300` 的 `mod tests`，新增 `a_full_check_reads_tree_nodes_and_stays_clean`
- **Change**: 在 `mod tests` 中新增 `#[tokio::test] async fn a_full_check_reads_tree_nodes_and_stays_clean()`。使用现有 `store("tree-node")` 创建存储，调用 `store.write_tree(b"RLTN full check node").await.unwrap()` 得到树节点 key；分别运行 `store.fsck(FsckOptions::default()).await.unwrap()` 与 `store.fsck(FsckOptions { full: true }).await.unwrap()`，断言两者都 `is_clean()`，并断言 full 报告的 `checked_objects > 0`。结束时用 `let _ = fs::remove_dir_all(&parent);` 清理临时目录。
- **Verify**: `cargo test -p rorolala-storage --all-features fsck`
- **Status**: done 2026-12-16

## Verification

按 `cargo ci check` 的顺序，本次改动会到达这些步骤：

- `cargo ci fmt` 与 `cargo ci fmt-check`：格式化改动的 Rust 文件。
- `cargo ci test`：先运行 `cargo test -p rorolala-storage --all-features`，重点确认新增测试与现有 fsck 测试通过。
- `cargo ci clippy`：检查 `fsck.rs` 的分派写法没有警告。
- `cargo ci doc`：确认 `FsckReport` 与 `fsck` 的文档更新可构建，且 `missing_docs` 通过。

不运行 `cargo ci i18n`，因为没有运行时文案变化；不运行 `cargo ci generated`，因为没有公共签名或生成文件变化；不运行 `dotnet-lint` 与 `dotnet-check`，因为没有 C# 改动；完整 gate 中的 `cargo ci integration-test` 会覆盖 `tests/cli` 对 `fsck` 命令的调用，但本次修复由单元测试直接证明。

## Out of scope

- `read_content` 仍为 content-only，`TransferableBackend::content`、`unreadable`、`extract_content` 不改。
- `storage extract-file` 不支持提取树节点字节，`storage ls-storaged` 的说明不改；如需处理另开 issue 或 plan。
- 不新增修复逻辑，不修改 `FsckReport` 字段与 JSON 形状。
- 不改 `list_all_keys`、`holds_tree`、`holds_content` 的实现。

## Revisions

| Date       | Base    | What changed                              |
| ---------- | ------- | ----------------------------------------- |
| 2026-12-16 | 63e3062 | 初版，根据 issue #22 与用户确认的决定编写 |

## Open questions
