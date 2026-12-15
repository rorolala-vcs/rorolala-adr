---
base-commit: 63e3062
date: 2026-12-16
work-on: fix/bring-landing-in-tree
---

# bring 在 Layout 已持有 Uuid 时拒绝落进树内

## Goal

修复 `src/write/bring.rs::resolve` 在落点位于树内时仍被 Layout 级 `Uuid` 去重拒绝的问题。完成后，在树目录内执行 `rola bring notes.md ./` 能把条目落为树的位置，即使 Layout 顶层也记录了同一个 `Uuid`；Layout 级落点仍拒绝重复 `Uuid`，`names_tree` 自引用拒绝保持不变。

## Decisions

| Decision        | Value                                                                                                                              | Why                                                                              |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| 判断顺序        | 在 `for Wanted` 循环开头先计算 `inside = inside_tree(root, &path)`                                                                 | 落点是否在树内决定 Layout 重复检查是否适用                                       |
| Layout 重复检查 | 只有 `inside.is_none()` 时检查 `layout.entry(id).is_some()` 并返回 `Refusal::Known`                                                | 同一个 `Uuid` 可以同时位于 Layout 路径与任意数量的树中，树内落点由树的暂存区判断 |
| 自引用拒绝      | `names_tree` 分支继续返回 `Refusal::Known(id.to_string())`                                                                         | 回答 issue #21 的开放问题 1；不新增 refusal 变体或 CLI 文案                      |
| 树内占用        | 保留现有 `landing_taken` 与 `place_free` 检查，不增加树级 `Uuid` 去重                                                              | 回答 issue #21 的开放问题 2；本次只修正检查作用域                                |
| 文档            | 更新 `Refusal::Known` 与 `resolve` 的文档说明，写明 Layout 持有拒绝只适用于 Layout 级落点                                          | 让契约与新行为一致                                                               |
| 测试            | 新增 `resolve` 回归测试：同一 `Uuid` 同时在传入 Layout 与树内落点时得到带 `inside` 的 `Wanted`，Layout 级落点仍为 `Refusal::Known` | 锁定 issue 描述的回归与作用域                                                    |

## Steps

### S1. 先计算 `inside_tree` 并把 Layout 重复检查限定到 Layout 级落点

- **Files**: `src/write/bring.rs:103-104`，`src/write/bring.rs:1489-1499`，`src/write/bring.rs:1517-1540`
- **Change**: 在 `resolve` 的 `for Wanted { id, data, path, .. } in matched` 循环中，把 `let inside = inside_tree(root, &path);` 从 Layout 检查之后移到循环开头。将现有的 `if layout.entry(id).is_some() { return Err(Refusal::Known(id.to_string())); }` 改为 `if inside.is_none() && layout.entry(id).is_some() { return Err(Refusal::Known(id.to_string())); }`，并删除原来位置重复的 `let inside = inside_tree(root, &path);`。保留 `names_tree` 分支、`landings.insert`、`layout.id_of(&path)`、`landing_taken` 与 `place_free` 检查不变。更新 `Refusal::Known` 的文档为 Layout 路径落点已持有该 `Uuid`，或落点命名了所在树；更新 `resolve` 的 `# Errors` 段落，写明 Layout 已持有的拒绝只在落点不在树内时适用。
- **Verify**: `cargo test -p librororala --all-features bring`
- **Status**: done 2026-12-16

### S2. 增加树内落点的回归测试

- **Files**: `src/write/bring.rs:2504` 的 `mod tests`，在 `a_place_inside_a_tree_is_brought_in_as_a_position` 附近新增 `a_tree_landing_is_not_refused_when_the_layout_holds_the_uuid`
- **Change**: 在 `src/write/bring.rs` 的 `mod tests` 中新增 `#[test] fn a_tree_landing_is_not_refused_when_the_layout_holds_the_uuid()`。使用现有 `two_workspaces("tree-layout-known")` 得到 `held` 与 `here`，取 `remote = Workspace::locate(&held).unwrap().layout().unwrap()`。在 `here/art` 下创建 `.rola-tree` 目录。调用 `resolve(&remote, &remote, &here, &["a.txt".to_owned()], Some(&art.display().to_string()), false)`，把 `remote` 同时作为远端 Layout 与本地 Layout，以模拟本地 Layout 已持有同一 `Uuid`；断言结果为 `Ok`，`wanted.len() == 1`，`wanted[0].id == remote.id_of(&path("a.txt")).unwrap()`，`wanted[0].path.as_str() == "art/a.txt"`，`wanted[0].inside` 为 `Some` 且 `inside.tree.root() == normalize(&art)`、`inside.path == "a.txt"`。再调用 `resolve(&remote, &remote, &here, &["a.txt".to_owned()], None, false)` 断言仍返回 `Err(Refusal::Known(_))`，证明 Layout 级落点未放宽。最后清理 `held` 与 `here`。
- **Verify**: `cargo test -p librororala --all-features bring`
- **Status**: done 2026-12-16

## Verification

按 `cargo ci check` 的顺序，本次改动会到达这些步骤：

- `cargo ci fmt` 与 `cargo ci fmt-check`：格式化改动的 Rust 文件。
- `cargo ci test`：先运行 `cargo test -p librororala --all-features`，重点确认新增测试与现有 `bring` 测试通过；同 crate 的 `write::track` 等相邻测试也会覆盖 `bring` 共享的暂存行为。
- `cargo ci clippy`：检查 `resolve` 的新条件与文档。
- `cargo ci doc`：确认更新后的 `Refusal::Known` 与 `resolve` 文档通过 `missing_docs` 与 intra-doc link 检查。

不运行 `cargo ci i18n`，因为没有运行时文案变化；不运行 `cargo ci generated`，因为没有公共类型或生成文件变化；不运行 `dotnet-lint` 与 `dotnet-check`，因为没有 C# 改动。完整 gate 中的 `cargo ci integration-test` 会运行 `tests/cli` 等真实程序测试，但本次修复由 `resolve` 单元测试直接证明。

## Out of scope

- 不新增 refusal 变体、退出码或 i18n 文案。
- 不改变 `place_free`、`landing_taken`、`names_tree` 的判定逻辑。
- 不把树内暂存的 `Uuid` 去重扩展到整棵树。
- 不改变 `resolve_root_tree` 的 Layout 重复检查。
- 不改变 `bring_in`、Desktop 或 C ABI 的调用接口。

## Revisions

| Date       | Base    | What changed                              |
| ---------- | ------- | ----------------------------------------- |
| 2026-12-16 | 63e3062 | 初版，根据 issue #21 与用户确认的决定编写 |

## Open questions
