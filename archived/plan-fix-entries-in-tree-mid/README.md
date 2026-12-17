---
base-commit: a56d88c
date: 2026-12-18
work-on: fix/entries-in-tree-mid
---

# 修复 entries-in-tree 的中优先问题

## Goal

修复审计 `todo/audit-entries-in-tree/AUDIT-2026-12-18-041635.md` 中的四个 Medium 问题：Unix 文件名里的 `\` 被静默当作路径分隔符；`rola track` 对树内直接路径不遵守树自己的 `.rolaignore`；`tree refresh-entries` 不优先使用本地 Layout head；部分 `tree reset <路径>` 删除整个 `staging/entries` U/V 记录。完成后，含反斜杠的文件名会被明确拒绝而不是生成幻影路径，树内忽略文件需要 `--include-ignored`，刷新先看本地 Layout 有路径的 head 再退回 Vault 副本，部分重置会保留其他 entry 的 U/V 记录。

## Decisions

| Decision           | Value                                                                                                                                                                                                                  | Why                                                                                                |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 反斜杠文件名       | 明确拒绝，不静默拆分为子目录；`LayoutPath::new` 仍把 `\` 当用户输入的分隔符，文件系统名字来自 `from_relative` 和树路径规范化时拒绝组件含 `\`                                                                           | 与现有对 `:` 的跨平台拒绝一致，避免树节点记录 Windows 无法落盘的路径                               |
| 反斜杠错误出口     | `track` 使用新 `FileKind::BadName`、`TrackFileError::BadName` 和新 i18n 文案；`tree add`、`tree status` 沿用 `TreeError::Path` 与现有 `tree.add.err_failed` 包装                                                       | 保留现有错误码分类，文案见 User-facing text                                                        |
| 树内忽略判定       | `track` 对位于树内的路径加载 `TreeRules::workspace(tree.root(), carry.rules.clone())`，用树根相对路径判定；Layout 路径继续用 Workspace 规则                                                                            | 与 `tree status`、`tree add`、`align` 使用同一套规则                                               |
| 刷新 head 优先级   | 本地 Layout 中有路径的条目优先；本地无路径的未绑定条目跳过，退回 Vault 副本；本地和副本都没有才是 `unknown`                                                                                                            | 符合计划 Data model 的“本地 Layout 条目优先”，同时不破坏用 `layout path remove` 后让副本生效的流程 |
| 部分 reset U/V     | 非空重置在写结构后调用 `staging.write_entry_updates(&updates_between(&recorded, &structure))`，不改为 `write_staged` 以免错误删除仍带描述或冲突的暂存结构                                                              | 保持现有描述与冲突处理，同时满足计划第 169 行的 U/V 一致性要求                                     |
| 与 High 计划的关系 | 本计划的 S3 会修改 `src/write/refresh.rs`；如果先执行 `todo/plan-fix-entries-in-tree-high` 的 S2，需保留其 `wanted: Option` 的递归形态并把本步骤的 `wanted_of` 用于 `current`、`refresh_structure` 和 `refresh_target` | 两份计划都改刷新函数，提前写明合并方式                                                             |

## User-facing text

`app/cli/rola/i18n/cmd_track.yml` 新增：

| Key                       | en                                                                                    | zh-CN                                                      |
| ------------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `track.err_bad_name`      | "`%{path}` cannot be recorded: a file name may not contain a backslash"               | "`%{path}` 无法记录：文件名不能包含反斜杠"                 |
| `track.err_bad_name_help` | "Rename the file without a backslash; a backslash is a path separator in a tree path" | "请把文件改名为不含反斜杠的名称；反斜杠在树路径中是分隔符" |

## Steps

### S1. 拒绝文件名中的反斜杠而不是拆成子目录

- **Files**: `modules/layout/src/path.rs:60-88`，`modules/tree/src/structure.rs:570-611`，`src/write/track.rs:691-698`，`src/write/track.rs:1503-1521`，`app/cli/rola/src/cmd_track.rs:494-497`，`app/cli/rola/src/cmd_track.rs:970-1010`，`app/cli/rola/i18n/cmd_track.yml`
- **Change**: 在 `LayoutPath::from_relative` 处理 `Component::Normal` 时，如果名字含 `\`，返回 `LayoutError::Path`；`LayoutPath::new` 保持按 `/` 与 `\` 切分用户输入。在 `modules/tree/src/structure.rs` 的 `normalize_path` 中改为只按 `/` 切分，遇到含 `\` 的路径组件返回 `TreeError::Path`，这样扫描得到的真实名字含 `\` 时 `tree add`、`tree status` 报错而不是生成幻影路径。`src/write/track.rs` 的 `file_path` 在调用 `from_relative` 之前检查 `relative` 的每个普通组件是否含 `\`，命中时返回 `Refusal::File { path: given, kind: FileKind::BadName }`；`FileKind` 增加 `BadName`，`cmd_track.rs` 映射到新 `TrackFileError::BadName`，`reason()` 用 `track.err_bad_name`，渲染器对该变体用 `track.err_bad_name_help`。同时检查 `entry::place_at`、`entry::places` 等从磁盘路径构造 `LayoutPath` 的调用在遇到非法名字时返回 `WriteError::InvalidPath` 而不是拆分路径。
- **Verify**: `cargo ci test -p librorolala`，`cargo ci test -p rorolala-tree`，`cargo test -p rola`，`cargo ci i18n`，新增测试覆盖：Linux 上树中含 `back\slash.txt` 时 `tree add` 退出非 0 且 staging 无 `back/slash.txt` 记录；`track 'tree/back\slash.txt'` 退出非 0 且输出 `track.err_bad_name` 文案；Layout 下 `track 'x\y.txt'` 同样拒绝而不是输出 0 条已记录
- **Status**: done 2026-12-18

### S2. 让 track 遵守树自己的 .rolaignore

- **Files**: `src/write/track.rs:1180-1275`，`src/write/track.rs:1546-1556`，`src/write/track.rs:2583-2598`，`modules/tree/src/rules.rs`
- **Change**: 在 `prepare` 处理命名文件或目录时，如果路径位于某棵树内（用 `Tree::locate(root, &disk)` 找到最近树，且 `disk` 不等于树根），按以下方式判定忽略：取 `tree.root()` 到 `disk` 的相对路径，构造 `TreeRules::workspace(tree.root(), carry.rules.clone())`，调用 `is_ignore` 判定相对路径。对树内文件在 `include_ignored` 为 false 且树规则命中时推入 `refused` 并返回 `Refusal::Ignored`；对树内目录同理使用目录标志。Layout 路径和树根仍走现有 `carry.rules`。把这段判定抽成 `prepare` 旁边的小 helper，避免文件与目录分支写法不一致。
- **Verify**: `cargo ci test -p librorolala`，新增单测和 `tests/cli` 的 `tree_align` 或 `tree_entries` 检查：记录含 `*.tmp` 的 `.rolaignore` 并提交后，`track t/b.tmp` 不带 `--include-ignored` 退出 `EC_ERR_TRACK_ARGUMENT` 且 staging 无变化；带 `--include-ignored` 成功写入 U 记录
- **Status**: done 2026-12-18

### S3. 让 refresh-entries 优先本地 Layout head

- **Files**: `src/write/refresh.rs:211-238`，`src/write/refresh.rs:385-520`，`src/write/refresh.rs` 测试模块，`book/vcs-knowledge/tree.md:196-216`
- **Change**: 在 `src/write/refresh.rs` 增加 helper `wanted_of(ctx, id) -> Option<MutableData>`：当 `ctx.scope.layout.path_of(id).is_some()` 时返回 `ctx.scope.layout.entry(id)`，否则返回 `ctx.copy.entry(id)`。`current` 和 `refresh_structure` 以及 `refresh_target` 都从这里取目标版本，不再直接只读 `ctx.copy`。如果 High 计划的 S2 已经合入，保持其“先递归 tree target，再比较外层 head”的顺序，并把 `refresh_target` 的 `wanted` 参数改成 `Option<&MutableData>` 由 `wanted_of` 提供。更新 `book/vcs-knowledge/tree.md` 的 `Refreshing positions` 段落，写明优先本地有路径的 Layout 条目，没有才读 Vault 副本。
- **Verify**: `cargo ci test -p librorolala`，新增单测：同一 UUID 在本地 Layout 有路径且版本为 v_local、副本版本为 v_copy 时刷新选中 v_local 并写回对应内容；本地条目只有未绑定记录（`remove_path` 后）而副本有 v_copy 时使用 v_copy；两者都无时仍报告 unknown。另在 `tests/cli` 的刷新相关帮助或输出检查中保持退出码 99 与 95 不变
- **Status**: done 2026-12-18

### S4. 部分 tree reset 保留其他 entry 的 U/V 记录

- **Files**: `src/write/tree_reset.rs:137-146`，`src/write/tree_reset.rs:620-690`，`modules/tree/src/staging.rs:209-237`
- **Change**: `reset_tree` 的非空分支在 `staging.write_structure(&structure)` 成功后，调用 `staging.write_entry_updates(&updates_between(&recorded, &structure))`，把 U/V 记录按 recorded 与新的 staged 结构重算；`updates_between` 从 `rorolala_tree` 导出使用。`empty` 分支继续调用 `staging.clear()`，`write_conflicts` 顺序不变。新增单测在 `src/write/tree_reset.rs` 的测试模块：构造 recorded 含普通文件、staged 含两个 entry 变化，`reset_at` 重置其中一个路径后，`staging.entry_updates()` 仍包含另一个路径的 U/V 记录且结构只剩另一个 entry。
- **Verify**: `cargo ci test -p librorolala`，`cargo ci test -p rorolala-tree`，`tests/cli` 的 `tree_entries` 增加部分 reset 后检查 `staging/entries` 文件存在并包含未重置路径的记录的用例
- **Status**: done 2026-12-18

### S5. 更新文档和 changelog

- **Files**: `book/vcs-knowledge/tree.md`，`dev/CHANGELOG-DETAILS.md`，`CHANGELOG.md`
- **Change**: 文档补充反斜杠名字拒绝规则、树内忽略规则适用于 `track`、刷新 head 优先级和部分 `tree reset` 的 U/V 记录说明。按 `changelog-entry` skill 用 `cargo changelog` 写修复条目并重新生成 `CHANGELOG.md`。
- **Verify**: `cargo ci generated`
- **Status**: done 2026-12-18

## Verification

按顺序运行本次改动触及的步骤：

1. `cargo ci fmt-check`
2. `cargo ci i18n`
3. `cargo ci test -p librorolala`
4. `cargo ci test -p rorolala-tree`
5. `cargo test -p rola`
6. `cargo ci integration-test`
7. `cargo ci clippy`
8. `cargo ci doc`
9. `cargo ci generated`

未触及 C ABI 头文件、C# binding、Desktop 和 `.NET` 项目，因此不跑 `cargo ci dotnet-lint` 和 `cargo ci dotnet-check`。

## Out of scope

- 让含反斜杠的文件名在 Linux 上作为普通名字录入和恢复；本轮只做明确拒绝。
- 改变 `rola track` 以外命令对 `.rolaignore` 的既有处理。
- 未绑定 Layout 条目的其它显示和存储语义。
- High 计划和 Low 计划的修复内容。

## Revisions

| Date       | Base    | What changed |
| ---------- | ------- | ------------ |
| 2026-12-18 | a56d88c | 初始草稿     |

## Open questions
