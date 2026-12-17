---
base-commit: cfa93f0
date: 2026-12-18
work-on: fix/entries-in-tree-2
---

# 修复 entries-in-tree 的平等对待问题（第二轮）

## Goal

修复审计 `todo/audit-entries-in-tree/AUDIT-2026-12-18-052425.md` 的 `AD-012` 到 `AD-019`，让树内 position 在 `rola hold`、`rola giveup`、`rola track`、`rola retrack` 上与树外 Layout 条目一样被处理：树内独有的 position 能正常持有和放弃，缺失路径不会折叠成整棵树，`track` 的持有检查覆盖树内 position 和整树提交，缺失文件的 `retrack` 与 Layout 路径一致，嵌套 tree target 写回保留 `pinned_description`，树目标 position 的干净检查与树条目使用同一套忽略规则，树内独有 position 的 `Uuid` 可作为 `retrack` 目标，并且树内 position 的 `retrack` 遵守 pending merge 门禁。

## Decisions

| Decision                   | Value                                                                                                                                                                                                                                                                                                                                | Why                                                                                                                                                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 树内独有 `Uuid` 的所有权   | 当 Vault Layout 副本和本地 Layout 都没有该 `Uuid` 条目、且 occurrences 全是树内 position 时，`plan` 不报 `Upstream`，而是把该 `Uuid` 的第一处 occurrence 记录（按树路径、位置路径排序）当作上游缓存；`apply` 不对它发起 Vault 交换，直接按 `Kind` 得出 `Owner(Some(me))` 或 `Owner(None)`，并把新 owner 写进 occurrence 的树 staging | Vault Layout 只保存 Layout 条目，`sync` 不会为树内 position 建条目；position 的 `EntryRecord` 已经带 owner，且状态读取在本地 Layout 不命名该 `Uuid` 时本来就读 record owner。这样不改协议，也不在 Vault Layout 制造无路径条目 |
| 无上游 position 的版本门禁 | 合成上游的 version 取第一处 occurrence 的 version；`--force` 仍可越过 version 和 `Changed`，永不越过 holder                                                                                                                                                                                                                          | 保持 Q5 和 Q10 的规则；没有 Vault head 时仍有一个确定的参照，多个 position 钉不同版本时按 `Version` 拒绝                                                                                                                      |
| 缺失路径                   | 树内路径在 `expand` 中必须满足 `disk.exists()`；不存在时与树外一样返回名称错误，退出 191                                                                                                                                                                                                                                             | 不再把拼错或删除的路径折叠成整棵树；已存在的普通文件或目录仍按 S14 折叠成树，不改变已有测试                                                                                                                                   |
| `track` 所有权门禁         | Vault 副本命名该 `Uuid` 时沿用 `status::split_with_copy` 的规则，副本 owner 为 `me` 才通过，`Some(other)` 和 `None` 都拒绝；副本不命名该 `Uuid` 时看 position 记录 owner，`None` 或 `me` 通过，`Some(other)` 拒绝；树根提交检查 staged 与 recorded 有差异的 position；`--force` 跳过整个门禁                                         | 与 Layout 路径的 `Unowned` 拒绝和 record owner 缓存保持一致，避免整树提交绕过其他账户的持有                                                                                                                                   |
| `retrack` 缺失工作区文件   | 树内文件不存在不算 dirty，非 `--only-index` 的 `retrack` 按 Layout 路径行为写回目标版本；路径是目录或内容不同仍算 dirty                                                                                                                                                                                                              | 对齐 `record_version` 只把 `diff.modified` 当作未记录改动；`--force` 仍可丢弃真正的修改                                                                                                                                       |
| `pinned_description`       | `entry.rs` 增加统一的记录构造 helper（例如 `record_of`），`record_for`、`write_back_projecting` 和 `write_position` 都经过它，嵌套树目标写回也补上 pinned description                                                                                                                                                                | 现在 `write_position` 的嵌套分支漏了该字段，导致 pinned tree 的状态误报                                                                                                                                                       |
| 树目标 position 的忽略规则 | `content_matches` 的 tree 分支使用 `TreeRules::workspace(disk, rules.clone())` 和 `include_ignored=false`                                                                                                                                                                                                                            | 与 Layout tree 条目的 `tree_changed` 使用树规则和隐藏忽略文件一致                                                                                                                                                             |
| `retrack` 目标 `Uuid`      | 本地 Layout 和 Vault 副本都查不到时，在本地 Layout 的 Layout trees 的 staged/recorded occurrences 中按树路径、位置路径顺序找第一条 `record.id() == uuid` 的记录，用 `record.data()` 作为目标 data；同时在 `switch_uuid` 增加 kind 校验，使 Layout 路径不能切到异类目标，和树内 `entry_switch` 一致                                   | 树内独有 position 的 `Uuid` 才能真正作为 target；kind 校验修复树外文件路径切到 tree 目标时缺少拒绝的问题                                                                                                                      |
| `retrack` pending merge    | 树内 position 的 fork、version 和换 entry 都读取 `Merging`：pending 且 `--only-index` 或非 `--force` 时返回 `Merging`；强制运行时在写入后调用 `end_merge` 并移除 variant file                                                                                                                                                        | 与 `record_version` 和 `switch_uuid` 的 merge 行为一致                                                                                                                                                                        |
| 界面与协议                 | 不新增命令、flag、退出码或 i18n key，不改变 `OwnershipChange` 形状                                                                                                                                                                                                                                                                   | 修复集中在库层，复用现有错误与文案；Vault 端强制树内 position 所有权需要另立计划                                                                                                                                              |

## Steps

### S1. 让树内独有的 position 能被 hold 和 giveup

- **Files**: `src/write/ownership.rs:361-473`（`plan`）, `src/write/ownership.rs:178-287`（`apply`）, `src/write/ownership.rs:1557-1590`（`settled`）, `src/write/ownership.rs:1736-1751`（`free`）, `src/write/ownership.rs:1774-2630`（测试模块）, `book/vcs-knowledge/tree.md:278-299`, `book/concepts/ownership.md:32-52`
- **Change**: 在 `plan` 中把 `occurrences_of` 的调用移到 `copy.entry(id)` 检查之前。`copy.entry(id)` 存在时保持现有流程；为 `None` 时，若 `layout.entry(id)` 也为 `None`、`places` 非空且每处 occurrence 都是 `Position::Entry` 且带 `record`，就以第一处 occurrence 的 `record.data()` 作为合成上游 `upstream` 并继续走 `settled` 与 `free`；否则仍压入 `Refusal::Upstream`。`settled` 和 `free` 不改签名，继续对合成上游比较 version 与 owner。在 `apply` 中按 `copy.entry(item.id)` 是否存在把 `wanted` 分成远端项和本地项：只有远端项进入 `OwnershipChange` 和 `runtime.block_on` 交换；本地项按 `Kind` 直接得到 `Ownership::Owner(Some(account.name()))`（`Hold`）或 `Ownership::Owner(None)`（`Giveup`），再按原 `wanted` 顺序合并 outcomes，保持现有循环写 `entries`、`changes`、`moved` 与 `write_owners`。没有远端项时跳过 runtime 与 daemon 调用。更新 `book/vcs-knowledge/tree.md` 与 `book/concepts/ownership.md`，写明 Vault Layout 和本地 Layout 都不命名的树内独有 `Uuid` 以 position 记录为 owner 缓存，`hold` 与 `giveup` 直接写 occurrence 的 staging；一旦该 `Uuid` 有 Layout 条目，仍由 Vault Layout 决定。
- **Verify**: `cargo ci test -p librorolala`。在 `src/write/ownership.rs` 测试模块增加用例：构造一棵树并把 position 放进 staging，copy Layout 不含该 `Uuid`；`plan(Kind::Hold)` 返回一个 `Wanted` 而非 `Upstream`；`apply` 不访问网络即写回 staging owner 为 `me`；再 `plan(Kind::Giveup)` 与 `apply` 清空 owner；记录 owner 为 `alice` 时 `hold` 得到 `Refusal::Taken`、`giveup` 得到 `Refusal::NotHeld`；同一 `Uuid` 两处 position 钉不同版本且非 force 时 `giveup` 得到 `Refusal::Version`。
- **Status**: done 2026-12-18

### S2. 拒绝树内缺失路径折叠成整棵树

- **Files**: `src/write/ownership.rs:722-783`（`expand`）, `src/write/ownership.rs:503-554`（`target_of`）, `src/write/ownership.rs:2114-2276`（测试模块）
- **Change**: 在 `expand` 里 `entry::tree_of(&root, &path).is_some()` 的分支中，先检查 `disk.exists()`；不存在时返回 `Err(given.clone())`，让 CLI 映射为现有的 `ErrorOwnershipName`，与树外缺失路径一致。`tree_under` 的树根分支保持（树根目录本身必然存在）。在 `target_of` 的树回落分支（`src/write/ownership.rs:537-551`）也检查 `root.join(path.to_path_buf()).exists()`，不存在时返回 `Ok(None)`，防止其他调用路径绕过 `expand` 把缺失路径折叠到树。已存在的普通文件和目录继续折叠成树，不改变现有 `a_tree_root_is_named_and_a_name_under_it_is_kept` 和目录相关测试。
- **Verify**: `cargo ci test -p librorolala`。扩展 `a_name_outside_or_missing_is_refused` 或新增用例：Workspace 内有一个 Layout 树 `main`，`expand(&workspace, &root, &["main/missing.psd"])` 返回 `Err`；`expand(&workspace, &root, &["main/plain-dir"])` 对存在的普通目录仍返回该路径；`plan` 对缺失路径不产生针对树 `main` 的 `Wanted`。
- **Status**: done 2026-12-18

### S3. 让 track 的持有检查覆盖树内 position 和整树提交

- **Files**: `src/write/track.rs:1022-1043`（Unowned 检查）, `src/write/track.rs:1117-1133`（树根提交检查）, `src/write/track.rs:1366-1375`（`prepare` 的 `Changed::entry`）, `src/write/track.rs:3388-3406`（`trees_held_elsewhere`）, `src/write/track.rs:3768-4609`（测试模块）, `modules/status/src/ownership.rs:141-176`（对照规则）
- **Change**: 在 `src/write/track.rs` 增加判断单个树内 position 是否被阻止的 helper：若 `copy.entry(id)` 存在，按 `status::split_with_copy` 的现有语义，`owner == Some(creator)` 通过，`Some(other)` 与 `None` 都阻止；若 copy 不命名该 `Uuid`，则 `record.owner()` 为 `None` 或 `Some(creator)` 通过，`Some(other)` 阻止。`planned` 在现有 Layout `unowned` 检查之后，对 `prepared` 中 `entry.is_some()` 的每个文件用 `file.id`、position 记录 owner 和 copy 检查，把阻止路径加入 `blocked` 并返回 `Refusal::Unowned`。树根提交方面，在 `trees_named` 与 `tree_needs_commit` 得到 `trees` 后，对每个将提交的 tree 读取 recorded 与 staged 结构，找出 recorded 中没有或记录内容不同的 position，逐个按同一 helper 检查，命中时同样返回 `Refusal::Unowned`，路径写成树 path 加 position path。`--force` 时跳过以上全部新检查；仅 owner 字段变化的 staged position 也按记录不同处理，错误路径与现有 `ErrorTrackUnowned` 共用。
- **Verify**: `cargo ci test -p librorolala`，`cargo test -p rola`。在 `src/write/track.rs` 测试模块增加用例：同一 `Uuid` 在 copy 中 owner 为 `other` 时，树内 position 的 plan 返回 `Refusal::Unowned`，`--force` 时跳过检查；copy 不含该 `Uuid` 但 position 记录 owner 为 `other` 时同样阻止，记录 owner 为 `None` 或 `creator` 时通过；树根提交中 staged 新增一个其他账户持有的 position 时返回 `Refusal::Unowned`，未变化的 recorded position 不阻止无关提交。
- **Status**: done 2026-12-18

### S4. 让 retrack 对缺失的树内文件按 Layout 路径处理

- **Files**: `src/write/retrack.rs:2173-2216`（`entry_dirty`）, `src/write/retrack.rs:2010-2016`（`entry_version` 检查）, `src/write/retrack.rs:2099-2103`（`entry_switch` 检查）, `src/write/retrack.rs:5337-5520`（测试模块）
- **Change**: 修改 `entry_dirty` 的 `LayoutEntryKind::File` 分支：先判断 `disk.exists()`，不存在时返回 `Ok(false)`；存在但不是普通文件或内容与 projection 不一致时仍返回 `Ok(true)`。这样非 `--only-index` 的 `entry_version` 会走到 `write_entry_work`，由 `write_entry_file` 创建父目录并写回目标版本内容，与树外 `record_version` 只把 `diff.modified` 当改动一致；`entry_switch` 的 `SwitchAction::Content` 也随 `entry_dirty` 得到相同结果。`Tree` 分支的缺失目录行为保持不变，并记入 `## Out of scope`。
- **Verify**: `cargo ci test -p librorolala`。在 `src/write/retrack.rs` 测试模块增加用例：树内 position 记录两个版本后删除工作区文件，不带 `--force` 的 `retrack_at(~1)` 退出成功并把文件内容恢复为目标版本，staging 写入 `V` 记录；文件存在但内容被改时仍返回 `WriteError::Precondition` 的 `Modified`；`--only-index` 仍不写工作区。
- **Status**: pending

### S5. 统一位置记录构造，保留嵌套 tree target 的 pinned_description

- **Files**: `src/write/entry.rs:126-141`（`record_for`）, `src/write/entry.rs:263-295`（`write_back_projecting`）, `src/write/entry.rs:307-336`（`write_position`）, `src/write/entry.rs:1398-1939`（测试模块）
- **Change**: 在 `src/write/entry.rs` 抽出一个小的记录构造 helper（例如 `record_of(scope, id, data, projection) -> Result<EntryRecord, WriteError>`）：当 `data.kind() == TargetKind::Tree` 时调用 `pinned_description(scope, &projection)` 并 `.with_pinned_description(...)`，否则不设置，再交给 `EntryRecord::of`。`record_for` 改为调用它；`write_back_projecting` 和 `write_position` 的嵌套分支也改为先取 projection 再调用它，删除三处重复的 `EntryRecord::of` 拼装。保持 `write_position` 的 `links` 为空时走 `write_back` 的现有路径。这样 `track`、`retrack`、`hold`/`giveup` 的 `write_owners` 以及共用 `write_position` 的其他命令写嵌套 tree target 时都保留 pinned description。
- **Verify**: `cargo ci test -p librorolala`。在 `src/write/entry.rs` 测试模块增加嵌套 tree target 的用例：外层 pinned tree 内有一个 pin 带 description 的内层 tree 版本的 position，调用 `write_position` 或 `write_back` 后读取写回的 `EntryRecord`，断言 `pinned_description()` 仍为原 description key 且新版本可被扫描读为干净；现有 `a_place_inside_a_pinned_tree_is_written_as_a_version_of_it` 等测试保持通过。
- **Status**: done 2026-12-18

### S6. 让 tree target position 的干净检查使用树的忽略规则

- **Files**: `src/write/ownership.rs:1623-1648`（`content_matches`）, `src/write/ownership.rs:1651-1707`（`tree_changed` 对照）, `src/write/ownership.rs:2366-2630`（测试模块）
- **Change**: `content_matches` 的 `record.is_tree()` 分支把 `TreeRules::empty(rules.clone())` 改为 `TreeRules::workspace(disk, rules.clone())`，并把 `scan_positions(..., true)` 改为 `include_ignored=false`，与 `tree_changed` 对 Layout tree 条目使用树规则并隐藏忽略文件一致。规则文件读取失败或结构读取失败仍返回 `false`，让调用方报 `Changed`。`positions` 的收集和 `inner.entries()` 比较保持不变。
- **Verify**: `cargo ci test -p librorolala`。在 `src/write/ownership.rs` 测试模块增加用例：一个 tree target position 的 pinned tree 工作区里有一个被该目录 `.rolaignore` 忽略的未记录文件，非 force 的 `giveup` 计划认为该 position 干净并产生 `Wanted`；同文件不被忽略或 `--include-ignored` 不在 ownership 路径时，若它是未记录工作仍会按原有规则比较。对应 Layout tree 条目的 `tree_changed` 行为不变。
- **Status**: done 2026-12-18

### S7. 让 retrack 的目标 Uuid 能解析树内独有 position 并补齐 kind 校验

- **Files**: `src/write/retrack.rs:2310-2369`（`recorded_entry`）, `src/write/retrack.rs:2412-2458`（`entry_source`）, `src/write/retrack.rs:1738-1885`（`switch_uuid`）, `src/write/retrack.rs:5244-5520`（测试模块）
- **Change**: 在 `src/write/retrack.rs` 增加 helper `tree_position_data(run, id) -> Result<Option<MutableData>, RetrackRefusal>`：当 `run.store` 存在时，按 `LayoutPath` 顺序遍历 `run.layout.entries()` 中 kind 为 Tree 的条目，用 `Tree::open`、`entry::base_structure` 和 `entry::occurrences` 读取 positions，返回第一条 `record.id() == id` 的 `record.data()`；读取失败按 `RetrackRefusal::Failed` 返回，store 不存在时返回 `Ok(None)`。`recorded_entry` 和 `entry_source` 的 `EntryTarget::Uuid` 分支在 copy 与本地 Layout 都查不到时调用该 helper，找到就当作 `EntryFound { id, data }`。同时在 `switch_uuid` 的 `Some(entry)` 分支比较 `source.kind()` 与 `data.kind()`，不同时返回与 `entry_switch` 相同的 `WriteError::Precondition`（`the target records another kind of thing`），避免 Layout 文件路径切到 tree 目标时把 kind 写成 File；相同 kind 的目标保持现有 `switched_data` 流程。
- **Verify**: `cargo ci test -p librorolala`。在 `src/write/retrack.rs` 测试模块增加用例：树内 position 的 `Uuid` 不在任何 Layout 记录时，从 `track_file` 创建的 Layout 文件路径 `retrack_at` 以该 `Uuid` 为目标成功，记录变为该 `Uuid` 且 version 为 position 的 version；位置 pin tree 版本、Layout 文件路径以它为 `Uuid` 目标时返回 `WriteError::Precondition`；`entry_switch` 现有 kind 拒绝仍通过。
- **Status**: done 2026-12-18

### S8. 让树内 position 的 retrack 遵守 pending merge 门禁

- **Files**: `src/write/retrack.rs:1908-1934`（`retrack_entry`）, `src/write/retrack.rs:1937-2138`（`entry_fork`、`entry_version`、`entry_switch`）, `src/write/retrack.rs:1637-1658`（`record_version` 对照）, `src/write/retrack.rs:1746-1759`（`switch_uuid` 对照）, `src/write/retrack.rs:2658-2682`（`variant_disk`）, `src/write/retrack.rs:5337-5520`（测试模块）
- **Change**: `retrack_entry` 先读取 `Merging::read(run.workspace.get_root())`，取得 `pending = merging.at(place.id).cloned()`。与 Layout 路径一致：`Recording::Fork` 在 `pending` 存在且 `!options.force` 时返回 `RetrackRefusal::Merging { path, variant: hex(*pending.variant()) }`；`Recording::Version` 和 `Recording::Entry` 在 `pending` 存在且 `options.only_index || !options.force` 时返回同一拒绝。需要强制处理 pending 的运行在写记录和工作区之前，用 `tree_diff_remembering` 计算一次 diff 并通过 `variant_disk` 找出 variant file 的磁盘路径，写入成功后调用 `end_merge(&mut merging, root, place.id, disk)` 清掉 merge 记录和 variant file；拒绝路径不写任何文件或 staging。树内 position 没有 pending 时保持现有路径，不额外读取 diff。
- **Verify**: `cargo ci test -p librorolala`。在 `src/write/retrack.rs` 测试模块增加用例：对树内 position 写入一个 `Pending` merge 记录后，`retrack_at` 的 `~1` 与 `--fork` 非 force 返回 `RetrackRefusal::Merging`，`--only-index` 版本移动也返回 `Merging`；`--force` 后 `Merging::read` 不再有该记录，且工作区或 staging 按目标动作更新；没有 pending 的现有 position retrack 测试保持通过。
- **Status**: done 2026-12-18

### S9. 更新文档和 changelog

- **Files**: `book/vcs-knowledge/tree.md` 的 Ownership and the Layout、Creating and moving positions、Refreshing positions 章节, `book/concepts/ownership.md` 的 Holding and letting go 章节, `dev/CHANGELOG-DETAILS.md`, `CHANGELOG.md`
- **Change**: 在 `book/vcs-knowledge/tree.md` 写明：树内独有 position 的 `Uuid` 由 position 记录的 owner 缓存承担 `hold`/`giveup`，Vault Layout 不建条目；缺失的树内路径与树外一样拒绝；`track` 的持有检查覆盖树内 position 和整树提交；`retrack` 缺文件恢复与 Layout 路径一致，目标 `Uuid` 可命中树内 position，pending merge 门禁覆盖 position。在 `book/concepts/ownership.md` 的 Holding and letting go 段落同步树内 position 的规则。按 `changelog-entry` skill 用 `cargo changelog` 为这次修复写入条目并重新生成 `CHANGELOG.md`。
- **Verify**: `cargo ci generated`
- **Status**: done 2026-12-18

## Verification

按顺序运行本次改动触及的步骤：

1. `cargo ci fmt-check`
2. `cargo ci test -p librorolala`
3. `cargo test -p rola`
4. `cargo ci integration-test`
5. `cargo ci clippy`
6. `cargo ci doc`
7. `cargo ci generated`

这次不改 i18n 文件、C ABI 头文件、C# binding、Desktop 和 `.NET` 项目，因此不跑 `cargo ci i18n`、`cargo ci dotnet-lint` 和 `cargo ci dotnet-check`。本机若 `cargo ci test` 全量仍在 `modules/workspace` 有既有失败，按现有约定只报告，不把它当成本计划的回归。

## Out of scope

- 不改变 Vault 所有权 action 的 `OwnershipChange` 形状，不为树内 `Uuid` 在 Vault Layout 创建无路径条目；Vault 端对树内独有 `Uuid` 的强制所有权需要另立计划。
- 不改变树内已存在的普通文件或普通目录折叠成树的既有行为，只拒绝不存在的路径。
- 不改变 `retrack` 对缺失 tree target 目录的 `Tree` 分支行为，本轮只对齐文件分支。
- 不改变 `tweak`、`cut`、`collapse`、`align` 和 `fs-ops` 的其他所有权或合并语义，除它们共享 `write_position` 的 `pinned_description` 修复。

## Revisions

| Date       | Base    | What changed |
| ---------- | ------- | ------------ |
| 2026-12-18 | cfa93f0 | 初始草稿     |

## Open questions
