---
base-commit: a56d88c
date: 2026-12-18
work-on: fix/entries-in-tree-low
---

# 修复 entries-in-tree 的低优先问题

## Goal

修复审计 `todo/audit-entries-in-tree/AUDIT-2026-12-18-041635.md` 中的三个 Low 问题：`tree cat-desc` 与 `tree ls-tree` 遇到树内 tree target 路径时静默读取外层树；`sync` 把 tree 刷新失败渲染成“工作区已修改，跳过”；`layout path remove` 后未绑定条目在列表里显示为路径 `.`。完成后，树 target 路径能读到 pinned 结构及其描述，刷新失败与 blocked 分开报告，无路径的条目不再伪装成根树 `.`。

## Decisions

| Decision                          | Value                                                                                                                                                                                                       | Why                                                                                                                    |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| tree target 路径解析              | `tree ls-tree` 和 `tree cat-desc` 在哈希目标之后、最近树解析之前，用 `entry::locate` 查目标路径；只有落在 `Position::Entry` 且 `data.kind()` 为 Tree 时返回该位置的 pinned 结构；其余路径保持现有最近树行为 | 既不破坏 `tree` 子目录路径的既有解析，又让 tree target 路径有正确结果                                                  |
| sync 刷新失败                     | `RefreshedTrees` 增加 `failed: Vec<RefreshFailure>` 字段，`RefreshFailure` 带 `path` 和 `error`，渲染到新 i18n key；`refresh_blocked` 只保留真正被修改而跳过的位置                                          | 让存储失败和 blocked 在输出与 JSON 中可区分                                                                            |
| `sync.result_refresh_failed` 文案 | 英文和中文原文见 User-facing text                                                                                                                                                                           | 与 `sync.result_refresh_blocked` 的句式对齐                                                                            |
| 未绑定条目显示                    | `EntryItem.path` 对无路径条目不写 `.`，改为空字符串；人类输出把空路径画成 `-` 占位；`rola entries` 默认过滤无路径条目，`rola layout entries` 保留它们并允许 `--uuid` 查到                                   | 与 `cmd_entries.rs` 文档“one an entry is at no path is left out”以及 `EntryItem.path` 的“empty when it is at none”一致 |

## User-facing text

`app/cli/rola/i18n/cmd_sync.yml` 新增：

| Key                          | en                                    | zh-CN                        |
| ---------------------------- | ------------------------------------- | ---------------------------- |
| `sync.result_refresh_failed` | "Could not refresh %{path}: %{error}" | "无法刷新 %{path}：%{error}" |

## Steps

### S1. 让 tree ls-tree 和 tree cat-desc 识别 tree target 路径

- **Files**: `app/cli/rola/src/tree/cmd_tree_ls_tree.rs:147-180`，`app/cli/rola/src/tree/cmd_tree_cat_desc.rs:100-130`，`src/write/entry.rs:78-221`，`tests/cli/src/main.rs`，`book/vcs-knowledge/tree.md`
- **Change**: 在 `resolve_structure` 的哈希分支之后、`locate(held, target)` 之前增加路径解析：当 `target` 是 `Some(text)` 时，用 `crate::tree::cmd_tree::resolve(cwd, text)` 得到绝对路径，减去 `held.get_root()` 得到 `LayoutPath::from_relative`；若成功，构造 `entry::Scope { workspace: held, layout, index, store, runtime }` 并调用 `entry::locate(&scope, &path)`。当返回 `Some(Located { data, position: Position::Entry { .. }, .. })` 且 `data.kind() == EntryKind::Tree` 时，用 `entry::projection_of(&scope, data.version())` 得到节点 key，再用 `TreeReader::new(store, key).structure()` 读取 pinned 结构返回；读取失败按现有 `ErrorTreeFailed` 包装。其他情况继续走现有 `locate(held, target)`。`cmd_tree_cat_desc` 复用 `resolve_structure`，因此路径形式的 `tree cat-desc` 会读到 pinned 描述；更新 `cmd_tree_cat_desc.rs` 与 `cmd_tree_ls_tree.rs` 的文档说明 tree target 路径也接受。在 `tests/cli` 增加检查：树 target 路径的 `tree ls-tree` 列出 pinned 内部条目，`tree cat-desc` 输出 pinned 描述，且与用版本哈希读取的结果一致；`book/vcs-knowledge/tree.md` 增加一句说明。
- **Verify**: `cargo ci test -p rorolala-tree`，`cargo ci test -p librorolala`，`cargo ci integration-test`
- **Status**: done 2026-12-18

### S2. 分开报告 sync 的刷新失败与 blocked 位置

- **Files**: `app/cli/rola/src/cmd_sync.rs:580-704`，`app/cli/rola/src/cmd_sync.rs:1250-1345`，`app/cli/rola/i18n/cmd_sync.yml`
- **Change**: 在 `cmd_sync.rs` 增加可序列化的 `RefreshFailure { path: String, error: String }` 结构，`RefreshedTrees` 增加 `failed: Vec<RefreshFailure>`。`refresh_trees` 的 `Err(error)` 分支和 `name_error` 把 `path` 与 `error.to_string()` 放进 `failed`，不再放进 `blocked`。`ResultSyncDone` 增加 `#[serde(default)] refresh_failed: Vec<RefreshFailure>`；`render_result_sync_done` 在 `refresh_blocked` 行之后对每个失败打印 `t!("sync.result_refresh_failed", path = ..., error = ...)`。更新 `i18n/cmd_sync.yml` 的两个语言，文案见 User-facing text。新增单测或 renderer-probe 检查：有 `refresh_failed` 时输出包含错误原因且不包含“工作区已修改，跳过”文案；有 `refresh_blocked` 时保持原输出。
- **Verify**: `cargo ci i18n`，`cargo test -p rola`，`cargo ci integration-test`
- **Status**: done 2026-12-18

### S3. 让无路径条目不再显示为根树路径 `.`

- **Files**: `app/cli/rola/src/layout/cmd_layout_entries.rs:163-203`，`app/cli/rola/src/layout/cmd_layout_entries.rs:289-350`，`app/cli/rola/src/layout/cmd_layout_entries.rs:380-440`，`app/cli/rola/src/cmd_entries.rs:108-130`，`app/cli/rola/src/layout/cmd_layout_entries.rs` 测试模块，`tests/cli/src/main.rs`
- **Change**: `entry_item` 在 `path` 为 `None` 时填 `String::new()`，仅在 `Some(path)` 且 `path.is_root()` 时填 `.`。`listed_entries` 增加是否只列有路径条目的参数；无 `--uuid` 且只列路径时过滤 `path.is_empty()` 的条目。`StateLayoutEntries` 增加 `named_only: bool` 字段和供 `rola entries` 使用的构造函数，`cmd_entries::handle_entries` 的本地与远程两条路径都用只列路径的构造，`layout entries` 保持列出未绑定条目且 `--uuid` 可以查到。人类表格与流式渲染把空路径显示为占位 `-`，JSON 的 `path` 为 `""`。更新现有单测 `an_entry_item_keeps_the_fields_and_path_a_listing_shows`：`None` 的期望从 `.` 改为空字符串；新增单测验证 `rola entries` 过滤未绑定条目而 `layout entries` 保留。在 `tests/cli` 增加 `layout path remove` 后 `entries --json` 不输出该 UUID 且 `layout entries --json` 的路径为空字符串的检查。
- **Verify**: `cargo test -p rola`，`cargo ci integration-test`
- **Status**: done 2026-12-18

### S4. 更新文档和 changelog

- **Files**: `book/vcs-knowledge/tree.md`，`book/app/cli/output.md`，`dev/CHANGELOG-DETAILS.md`，`CHANGELOG.md`
- **Change**: 文档记录 tree target 路径可用于 `ls-tree` 和 `cat-desc`、sync 的刷新失败文案、未绑定条目在 `entries` 与 `layout entries` 中的显示规则。按 `changelog-entry` skill 用 `cargo changelog` 写修复条目并重新生成 `CHANGELOG.md`。
- **Verify**: `cargo ci generated`
- **Status**: done 2026-12-18

## Verification

按顺序运行本次改动触及的步骤：

1. `cargo ci fmt-check`
2. `cargo ci i18n`
3. `cargo ci test -p rorolala-tree`
4. `cargo ci test -p librorolala`
5. `cargo test -p rola`
6. `cargo ci integration-test`
7. `cargo ci clippy`
8. `cargo ci doc`
9. `cargo ci generated`

未触及 C ABI 头文件、C# binding、Desktop 和 `.NET` 项目，因此不跑 `cargo ci dotnet-lint` 和 `cargo ci dotnet-check`。

## Out of scope

- `tree status` 和 `tree diff-stat` 对树内非 entry 子路径的解析语义。
- High 计划和 Mid 计划覆盖的修正。
- 为 `rola entries` 增加新的过滤参数。

## Revisions

| Date       | Base    | What changed |
| ---------- | ------- | ------------ |
| 2026-12-18 | a56d88c | 初始草稿     |

## Open questions
