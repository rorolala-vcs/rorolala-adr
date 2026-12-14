---
base-commit: 1fa47175
date: 2026-12-11
work-on: wip/entries-in-tree
---

# 树内条目（entry）

> 状态：Q1 到 Q11 和 Q21 已定，`## Open questions` 为空。S1 到 S21 已完成，已提交为 `9b3304c4`、E2E 自测修复为 `1a8c45d7`、视觉调整为 `374d1f6d`，都推到 `origin`；工作区在 `wip/entries-in-tree`。
>
> 关系：`todo/plan-path-commands` 的 Q19 阻塞在树的形态上。本计划定下 entry 的数据模型和命令语义后，要回头更新那份计划的 Q19 和跨形态 `mv` 的边界。
>
> 位置：`todo/` 被 git 忽略，本计划是本地文档。要提交需要 `git add -f todo/plan-entries-in-tree/README.md`。

## 进度与交接

- 已办：S1 到 S15 已提交；S16 到 S21 已提交为 `9b3304c4`，E2E 自测修复提交为 `1a8c45d7`，都推到 `origin`（`todo` 首次为 `8bc2427`）。S16 完成 C ABI entry 访问器、`tests/ffi-c` 树用例和依赖修复，ABI 版本保持 `10300`（见 S16 Status）。S17 完成 `tree.md` 与 12 条 S1 到 S4、S8 到 S16 的 changelog。S18 到 S20 完成 `rola align` 对树内 entry 的读取、删除、跨树和跨 Layout 移动、rename/break/restore，`TreeStatus` 的 entry rename，以及 `tree_staged` journal 与 undo。S21 完成 help 和错误文案、`tests/cli` 的 `tree_align` 场景、`book` 与 3 条新 changelog entry。E2E 自测发现并修复扫描位置、嵌套状态、刷新覆盖、fs-ops 嵌套移动、树目标删除、align 恢复顺序、忽略规则、staged 删除恢复、staged 恢复存储、目录工作 journal 和 status 输出等问题，见 `## E2E 自测`；`librorolala` 464、`rorolala-tree` 91、`tests/tree` 315、`tests/cli` 1044 项。最终闸门：`fmt-check`、`i18n`（2729 键）、`clippy`、`doc`、`generated`、`dotnet-lint`、`dotnet-check`、`integration-test`（`it-cli` 1044、`it-tree` 315、.NET 825）退出 0，`cargo dev export` 与完整 `export` 通过。
- 未办：无。等待用户人工 review；全量 `cargo ci check` 的 `test` 一步因本机既有的 `modules/workspace` 失败没有跑，其余触及步骤的退出码见 E2E 与各步 Status。
- 恢复：`git switch wip/entries-in-tree`。当前工作区已在该分支。
- 本地限制：`cargo ci test` 全量在这台机器上过不去，`modules/workspace` 的 `init::tests::a_workspace_from_before_one_layout_adopts_the_layout_it_worked_in` 在 `fs::remove_dir_all` 上报 `NotADirectory`，和本计划无关（CI 上 `test` 两个平台都过）。`tests/ffi-c` 的依赖缺失已在 S16 修好，本机用 clang 手工跑通 `ffi-tree`，集成套件在 Windows 和 musl 上仍跳过它。`tests/layout` 在完整权限下通过。

## Goal

让树版本能记录树内条目：一个路径指向某个 `Uuid` 的一个 version，并携带完整的 entry 记录与投影 key。树内条目不进入 Layout 的 entries，但享有完整的版本语义，包括 `track`、`retrack`、`tweak`、`cut`、`collapse`、`status`、`hold`/`giveup` 和 `sync` 刷新。任务完成后，树内条目和 Layout 条目在版本命令、所有权和状态读取上只差记录位置。

## Baseline

S1 之前的状态，留在这里是为了说明每一步为什么存在。其中的“现在”读作“动手前”：S1 之后的现状见 `## 进度与交接` 和每一步的 Status。

### 树版本动手前能记录什么

- 节点格式是 `RLTN` v1，入口是 `modules/tree/src/node.rs:18` 的 `MAGIC` 和 `:24` 的 `VERSION`。
- 节点条目只有三种：`NodeEntryKind::File`、`Directory`、`Symlink`（`modules/tree/src/node.rs:38`）。
- 结构投影 `TreeEntry` 也只有三种 kind（`modules/tree/src/structure.rs:16`、`:78`）。`TreeStructure::build` 在 `:202` 负责 canonical 化，`:272` 的 `content_keys` 只收集 file 的 storage key 和 description。
- 节点编码在 `put_entry`（`modules/tree/src/node.rs:941`），解码在 `take_entry`（`:966`）。未知 kind 直接 `TreeError::Malformed`。
- 树版本由 `rola track` 提交：`src/write/track.rs:2335` 的 `commit_tree` 读取 staging 或扫描结果，写节点、写 version，再更新 Layout 条目（`:2540`）。没有独立的 `tree commit` 命令。

### 版本命令现在怎样绕过树

- `src/write/retrack.rs:2483` 的 `tree_above` 把树内路径重定向到最近的树。
- 调用点：`app/cli/rola/src/cmd_retrack.rs:406`、`:502`，`cmd_tweak.rs:333`，`cmd_cut.rs:218`、`:239`，`cmd_collapse.rs:218`、`:242`，`src/write/tweak.rs:2297`、`:2417`，`src/write/cut.rs:297`，`src/write/collapse.rs:331`。
- 因此树内路径今天没有自己的 uuid 或 version，只有整棵树有。

### 创建和移动现在怎样处理树

- `tree init` 把目录里的 Layout 条目折叠成普通 file 条目，随后删除 Layout 条目：`src/write/tree_init.rs:214` 到 `:237`。
- `rola bring` 的 `resolve` 以 Workspace root 读目的地（`src/write/bring.rs:1488`），`bring_in` 写 Layout 条目（`:2196`、`:2225`）。`BringMode::RootTree`（`:70`）是整棵根树接管，不是树内条目。
- `rola fs-ops mv` 用 `touched`/`inside` 把路径读成 Layout path（`app/cli/rola/src/cmd_fs_ops.rs:438`、`:464`），`plan_mv` 在 `mv.rs:436`。树内路径不会产生 entry。
- `rola fs-ops cp` 在 `app/cli/rola/src/cmd_fs_ops/cp.rs:326` 的 `plan_cp` 里为新路径创建 `Uuid::new_v4()`，沿用源的 `MutableData` 和 version。它没有 `--keep-uuid`。

### 所有权和状态现在怎样看树

- `rola hold`/`giveup` 的 `expand` 把树内任何路径折叠成树本身：`src/write/ownership.rs:324` 的 `expand`，`:380` 的 `tree_under`。
- `settled` 在 `src/write/ownership.rs:1143` 检查 version 和 `Changed`，`tree_changed` 在 `:1172`。它只看被命名的那个路径。
- `src/write/ownership.rs:295` 到 `:301` 在 `--force` 时跳过整个 `settled`。按 Q10，`--force` 是用户的显式覆盖，可以越过 version 和 `Changed`，永不越过 holder。因此要改的是非 force 路径：它必须枚举同一 `Uuid` 的所有 occurrence，而不是只看一个路径。
- 树状态由 `modules/tree/src/status.rs:123` 的 `compare` 比较 recorded、staged 和 work，`:189` 的 `compare_nodes` 按节点 key 走。
- C ABI 把树 kind 暴露成字符串：`src/lib.rs:314` 的 `TreeEntry::kind`，只有 `file`、`directory`、`symlink`。
- Desktop 读 `TreeChange.Kind` 字符串来画树行（`app/desktop/Plugins/RorolalaVCSPlugin/TreePanel.cs:1314`），没有单独的 tree entry kind 枚举。

### 传输和回收现在怎样看树

- `src/write/sync.rs:746` 的 `chain_store_keys` 收集版本链和树节点，`:775` 用 `structure.content_keys()` 收集内容。
- `src/write/sync_apply.rs:871` 的 `receive_tree` 把结构写回工作区，`:911` 的 `remove_stale` 删除旧结构命名的路径。
- `src/gc.rs:305` 的 `expand` 按节点走，`:341` 处理每个节点条目。
- `modules/status/src/existence.rs:192` 用 `read_structure` 判断树的内容是否齐全。

### align 现在怎样看树

- `settle_outcome` 在 `src/write/align.rs:616` 到 `:651` 用 `find_tracked_tree` 找最近的树。`Restore` 和 `RestoreDelete` 在 `:622` 路由到整棵树；`RestoreModify` 和 `RestoreStaged` 在 `:632` 路由到树内单个文件；`Rename`、`Delete`、`Move` 和 `RestoreMove` 在 `:645` 继续走外层的 `after_tree`。
- `after_tree` 在 `src/write/align.rs:1147` 读 `tree_diff_remembering` 生成 `TreeDiff`。`TreeDiff` 把树当一个 Layout 条目，不读树内部；树内路径不在 `lost`、`renamed` 或 `untagged` 里。
- `delete` 在 `src/write/align.rs:1907` 要求 `diff.lost.contains(path)`，`assert_move` 在 `:2221` 要求 `diff.lost` 或 `diff.renamed` 且 `layout.id_of(path)` 有值，`rename` 在 `:2105` 要求 `rename_of(diff, path)`。树内路径没有 Layout id，也不在外层 diff 里，因此这些模式会以 `NotLost` 或 `NoRename` 拒绝。
- 用户审计的三个例子现在都失败：`rola align tree/file --delete` 拒绝，`rola align tree/file --move outside` 拒绝，`rola align tree/file --restore-delete` 在 `:622` 把整个树恢复，而不是恢复这个文件。
- `restore_tree_file` 在 `src/write/align.rs:1623` 只处理 `RestoreModify` 和 `RestoreStaged`，其它模式在 `:1689` 返回 `TreeUnsupported`。
- `write_tree_entry` 在 `src/write/align.rs:1696` 只处理 `File`、`Symlink` 和 `Directory`，没有 entry 分支。
- `rola align` 在 `app/cli/rola/src/cmd_align.rs:324` 打开 journal，记录 Layout 和文件效果。树内 entry 或普通文件的 staging 变化需要 `TreeStaged` 效果，否则 `rola undo` 回退不了。

### track 现在怎样路由树路径

- `names_tree` 现在用 `Tree::locate(...).is_ok()` 判断，所以树根和树内路径都进 tree slot、都走 `commit_tree`。
- 现有集成用例只对树根做 `track tree`，没有用例锁住树内路径的旧行为，所以把路由收窄成「只有树根」不会踩到既有断言。
- `write_file_version`（`src/write/index.rs:32`）可以直接复用给树版本：storage 取新根节点 key，因此「从内向外建子版本、再更新父 entry」可实现，每层是一个文件版本加若干树版本，creator/message 用本次 run 的。
- `Changed` 需要能表示「树内位置」（Tree + 相对路径），所以 `prepare` 需要 store/index/runtime，嵌套位置的记录要从 pinned 版本里读；`enumerate` 不用改，它按 `data.version()` 比 storage，entry 的记录本来就带 version；`commit` 在写完 version 后改走 `entry::write_back`，而不是 Layout batch。

### S1–S4 的落地现状

- S1（`EntryRecord`、`EntryKind::Entry`）、S2（节点编解码）、S3（scan/status/merge）、S4（`src/write/entry.rs` 的解析、写回和 U/V 记录）都已完成，`rorolala-tree` 85、`librorolala` 428 全绿，fmt/i18n/clippy/check 全 0。
- S4 的 `write_back` 只写树直接持有的 entry；嵌套 position 以 `Precondition` 拒绝，等 S5／S11 的子版本写入。

### S5–S8 的落地现状

- S5：`names_tree` 和 `trees_named` 只把树根当树，树内路径改走 entry 流程；`prepare` 用 `place_of` 记 `Changed::Inside`，`commit` 之后由 `entry::write_position` 写回 staging。子版本写入器是 `entry::write_inside`（先写 index，再逐层重建父 entry），`write_position` 在它之上。
- S6：`retrack_path` 在 `tree_above` 之前用 `entry::locate` 识别树内位置，版本目标和 entry 目标都落到记录与 `projection`；fork 换新 `Uuid`。
- S7：`tweak`、`cut`、`collapse` 共用 `tweak::place_of`（Layout 优先，树内位置其次，普通树内路径回落到 `tree_above`）和按位置的 `apply_with`；tree target 用 `scan` 判脏后 `put_back`。
- S8：`Wanted.inside` 让 `resolve` 认出落点在树内；`place_free` 读 staged 结构拒绝已占位置，`names_tree` 拒绝自指与祖先树；`bring_in` 把内容写进工作区、记录写进 staging，Layout 不加条目；`entry::write_back_projecting` 让记录用已经读到的 store key。
- 到今天为止，树内位置在 `track`、`retrack`、`tweak`、`cut`、`collapse`、`bring`、`fs-ops`、`tree init`、刷新（S11/S12）、传输与 GC（S13）、所有权（S14）、状态（S15）、ABI（S16）和 align（S18 到 S21）上都已可读写。
- 一条踩过的坑：`cargo ci integration-test` 的输出被 `tail` 吞掉时，判据看 `.cache/reports/collect/integration-test.windows.ok|.err` 的时间戳，不要读 `.cache/reports/result.md`（那是旧的汇总）。

## Data model

### Entry 记录

一个 entry 是树结构里的一个位置，它固定一个 `Uuid` 的一个 version，并把该 version 的内容投影成文件或目录。它同时携带完整的 entry 记录，因为树内条目没有自己的 Layout entry：

```rust
pub struct EntryRecord {
    /// The entry identity this position follows.
    id: Uuid,
    /// What the entry is: a file or a tree.
    kind: rorolala_layout::EntryKind,
    /// Who holds it, when an account does.
    owner: Option<String>,
    /// The version this position pins.
    version: Blake3Hash,
    /// What it says about itself.
    description: String,
    /// The chunking policy this position prefers.
    preference: Option<String>,
    /// The content the version projects to: a file's storage key, or a tree's root node key.
    projection: Key,
}
```

`kind` 决定 entry 投影成 file 还是 tree。`version` 不能是 `[0; 32]`，因为根版本没有内容。`projection` 也不能是 `[0; 32]`。`EntryRecord::data()` 把记录转成 `MutableData`，`EntryRecord::of(id, &MutableData, projection)` 反向构造。serde 里记录的 kind 叫 `target_kind`，和 `TreeEntry.kind` 区分。

`TreeEntry` 增加 `record: Option<EntryRecord>`，并增加 `TreeEntry::entry(path, record)` 和 `TreeEntry::record()`。`EntryKind` 增加 `Entry = 4`。entry 在父结构里是一个叶子，不能有子路径。

### Node 字节

保留 `RLTN` v1 和现有三种条目的编码，只增加 kind 4。旧构建读到 kind 4 会以 `TreeError::Malformed` 拒绝，读旧树不受影响。版本号不升，因为 frame 和字段布局没变，只是 kind 集合扩大。

```text
entry: kind u8 | name u32+utf8
  entry: target kind u8 | flags u8 | uuid 16 | version 32 | projection key 32
         | owner text (when flags bit 0) | description text | preference text (when flags bit 1)
```

- `target kind` 用 `rorolala_layout::EntryKind::id()`：`0` 是 file，`1` 是 tree。
- `flags` 的 bit 0 表示 owner 存在，bit 1 表示 preference 存在。其余 bit 必须为 0。
- 所有 text 是 `u32` 长度加 UTF-8，和现有 `put_text`/`take_text` 一致。
- 解码时拒绝未知 `target kind`、未知 flag、根版本、零 projection，以及不是 canonical 的字节。

### Canonical 规则

- entry 的 `name` 和 file 一样，是一个路径组件，normalize 后按名字排序，不能重复。
- entry 不能是父路径。`TreeStructure::build` 的父检查把非 `Directory` 都当叶子，entry 自然适用。
- 同一个 `Uuid` 可以在同一棵树里出现多次；同一个路径只出现一次。每次出现是独立的 pin。
- 同一个 `Uuid` 的不同 entry 可以 pin 不同 version，拥有不同的 owner、description 和 preference。刷新是逐个 entry 的。
- 树的 version 由节点字节决定，因此 entry 的 `id`、记录字段或 `projection` 任何变化都会产生新的树版本。

同一个 `Uuid` 可以同时出现在 Layout 条目和若干树内 entry 里。Layout 条目是这个 Workspace 的本地 head，树内 entry 是位置上的 pin。刷新时先读本地 Layout 条目，没有则读 Vault 缓存副本；`giveup` 检查所有位置，见 S14。`track` 更新一个 entry 时，owner 取 creator，description 置空，preference 沿用 entry 自己的；刷新更新 entry 时，owner 取 upstream，description 和 preference 保持 entry 自己的。这和现有 `track` 与 `sync` 对 Layout 条目的写法一致。`tree add` 命中被修改的 entry 时把它当普通文件或普通目录暂存，相当于显式脱开 entry；更新 entry 的版本走 `track`。只有本地独有、Vault 也不认识的 `Uuid` 没有 head，刷新报告 unknown；它仍然可以被 `track` 沿自己的 pin 前进。

所有权以 Vault 的 Layout 为准，entry 的 owner 是 pin 或刷新时的缓存。`hold`/`giveup` 成功后，对每个 occurrence 把新 owner 写进树的 staging，树的版本仍由用户提交；不写入树时，entry 的 owner 在下次刷新时更新。状态读取时，本地 Layout 有同一 `Uuid` 的条目就以它为准，没有则以 entry 的记录为准。

### Staging 的 U/V 记录

树的 staging 保留完整的 staged structure，事实源仍是 `.rola-tree/staging/tree`。旁边增加 `.rola-tree/staging/entries`，记录从 recorded 到 staged 的条目变化：

```text
U\t<path>\t<old-uuid>\t<new-uuid>
V\t<path>\t<uuid>\t<old-version>\t<new-version>
```

- `U` 是 uuid 变化。`<old-uuid>` 为 `-` 表示这个路径从没有 entry 变成有 entry（普通文件签入、bring、cp、mv 入树）。`<new-uuid>` 不会是 `-`。
- `V` 是同一个 uuid 的 version 变化。
- 路径是树根相对路径，`/` 分隔。路径里的 `\`、制表符、换行写成 `\\`、`\t`、`\n`，一行一条记录。
- 记录按路径排序，一个路径只保留一条。后一次更新替换前一次，记录始终描述 recorded 到当前 staged 的最终差异。uuid 变了记 `U`，否则 version 变了记 `V`。
- 删除不写记录，结构差异已经说明。移动是结构变化；移动到的新路径如果原本没有 entry，写一条 `U <new-path> - <uuid>`。
- 记录文件缺失或读不懂时，读方退回结构差异，不阻止 `track`。staging 清理时和 `tree` 文件一起删除。
- 每次写 staged structure 后，用 recorded 与 staged 的差异重算记录；`stage_paths`、`tree_remove`、`write_back` 和 `refresh` 都走同一个 helper，避免记录和结构不一致。
- `EntryUpdate` 枚举放在 `modules/tree/src/staging.rs`，提供 `entry_updates()`、`write_entry_updates()`、`record_entry_update()`，`clear()` 同时删除记录文件。

### 投影和 scan

entry 的 `projection` 让树结构保持自包含。读取和写出内容不需要 VCS index：

- file target：`projection` 是文件内容 key，和普通 file 的 `storage` 同义。`content_keys` 收集它。
- tree target：`projection` 是子结构根节点的 key，和 tree version 的 `storage_hash` 同义。节点遍历跟随它，`content_keys` 不把它当内容 key。

`scan` 需要知道哪些路径是 entry，才能把工作区内容读回结构：

- file target：读取文件，摘要等于 `projection` 时产出 entry，否则产出普通 file 条目。后者让状态显示为 entry 被修改，`track` 可以据此创建新版本，`tree add` 可以显式脱开 entry 变成普通文件。
- tree target：把目录按子树扫描并构造节点，根 key 等于 `projection` 时产出 entry，否则产出子树条目。状态只在 entry 路径报告修改，`track` 可以据此创建子版本。

`compare` 对 Entry 与 File、Entry 与 Directory 的特殊情况报告 `Modified`，kind 仍是 `Entry`，避免把“entry 内容变了”说成“类型变了”。

### 记录位置和写回

新增一个路径解析层，供所有版本命令使用：

```rust
pub enum Position {
    Layout(LayoutPath),
    Entry { tree: Tree, path: String },
}

pub struct Located {
    pub id: Uuid,
    pub data: MutableData,
    pub position: Position,
}
```

`locate` 先按 `local_path` 得到 Layout path，命中 `layout.id_of` 时返回 Layout。否则找最近的树，读 staged 结构（没有则读 recorded 结构），如果相对路径是 entry 就返回 Entry。路径落在 tree target 的 entry 内部时，按 Q3 递归进入子结构，用 visited set 防环。其余路径不是 entry。

`write_back` 对 Layout 用 `layout.batch().update_entry`，对 Entry 在 `Staging::lock` 保护下读 staged 结构（没有则读 recorded），替换 entry 的记录，写回 staging，并在 U/V 记录里写下这次变化。树的版本仍由对树根的 `track` 提交。S4 收窄了范围：`write_back` 只写树直接持有的 entry，嵌套 position 以 `Precondition` 拒绝，等 S5／S11 的子版本写入器接管。

### track 的范围

- 路由：`names_tree` 收窄成只把树根放进 tree slot。树内路径（entry、普通文件、tree target 内部）改走 entry 流程，不再整体走 `commit_tree`。现有用例只锁住树根行为，改动不破坏既有断言。
- 已有 entry：`track` 以 entry 的 version 为 base 创建新 version，更新记录和 `projection`，写回 staging，记 `V`。
- 树内普通文件：`track` 创建新 `Uuid`、version 和 entry，写回 staging，记 `U <path> - <uuid>`。
- tree target 的 entry：`track` 进入子结构，先递归处理其中的 entry，再用子工作创建新的子版本，更新父 entry 的 version 和 `projection`，记 `V`。子版本先写 index，再写父 entry，失败时父 entry 不变。
- 树内普通目录：本轮不创建新的 tree entry，仍按普通目录工作处理。新 tree entry 的创建是第二阶段。
- `Changed` 增加「树内位置」（Tree + 相对路径）。`prepare` 因此需要 store/index/runtime，嵌套位置的记录从 pinned 版本里读；`enumerate` 不变；`commit` 写完 version 后走 `entry::write_back`，不走 Layout batch。
- 子版本写入器：在 `src/write/entry.rs` 增加按层重建的写入器 `rebuild_above`，复用 `write_file_version`（`src/write/index.rs:32`），storage 取新根节点 key；每层一个文件版本加若干树版本，creator/message 用本次 run 的。S5 先用它，S11 的 refresh 复用同一趟。

### S5 的落地顺序

S5 是这份计划里最大的一步，必须整块完成，不能留半截把 `track` 置于不可用状态。按下面的顺序做，每个子块单独编译加测过再往下：

1. 抽出「子版本写入器」`rebuild_above`（`src/write/entry.rs`），单独测。已通过（9 个测试）。
2. 收窄 `names_tree`，把只含 tree root 的路由留下、树内路径改走 entry 流程；给 `prepare` 加 entry 分支：新增 `place_of` helper 放在 `prepare` 旁边，`Changed` 表示树内位置（Tree + 相对路径），该分支需要 store/index/runtime，嵌套位置的记录从 pinned 版本里读。
3. `commit` 写完 version 后接 `entry::write_back`，补 `tests/cli` 的两条集成用例（树内 `track` 普通文件后 `tree ls-tree` 出现 entry、`tree status` 出现 U 记录；tree target 内 `track` 后父 entry 记 V）。

## align 边界

`rola align` 只处理树内 entry。普通文件没有 uuid 和 version，删除、移动和 rename 不在 align 的范围内；它们由 `tree add`、`track` 或 `fs-ops` 处理，`tree status` 把普通文件的移动直接视作删除和新建。align 必须先按树的 staged 或 recorded 结构和树的 `TreeStatus` 读 entry，而不是用外层 `TreeDiff`。

| 场景                                                    | 行为                                                                                                                                                                        |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 树内 entry 被外部删除，`--delete`                       | 树的 staging 移除 entry，记 U/V；树的 version 由 `track` 提交                                                                                                               |
| 树内 entry 移动，`--move`                               | 树 staging 移动 entry 路径，保留 uuid 和 version                                                                                                                            |
| 树间 entry 移动，`--move`                               | 源树 staging 删除，目标树 staging 创建；保留 uuid 和 version                                                                                                                |
| 树内 entry 到树外，`--move`                             | 树 staging 删除；外部新增 Layout 条目，保留同一个 uuid、version 和记录；目标 tree target 写 `.rola-tree`、baseline 和 local id；外部已有同 uuid 的 Layout 条目时 align 失败 |
| 树外 Layout entry 到树内，`--move`                      | 外部移除 Layout 条目；树 staging 创建同 uuid、version 的 entry                                                                                                              |
| 树内 entry 移动被 reading 找到，`--rename` 或 `--break` | 用树的 `TreeStatus` 的 rename 检测确认或撤销，不用外层 `TreeDiff`                                                                                                           |
| 树内 entry，`--restore-delete` 或 `--restore-move`      | 只恢复这个 entry，不恢复整棵树                                                                                                                                              |
| 树内普通文件                                            | 不由 align 处理；返回 `NotAnEntry`，提示用 `tree add`、`track` 或 `fs-ops`                                                                                                  |
| 树外普通文件                                            | 不由 align 处理                                                                                                                                                             |
| journal 和 undo                                         | align 的树 staging 变化写 `TreeStaged`，带 structure、conflicts 和 U/V 的前后状态                                                                                           |
| 提交                                                    | align 只写 staging，树的 version 由 `track` 提交                                                                                                                            |

### 已确认的 align 规则

- align 只处理 entry。普通文件的删除、移动和 rename 不在 align 的范围内。
- 普通文件的移动视作删除和新建，由 `tree add`、`track` 或 `fs-ops` 记录。
- 树内 entry 移动是 entry move，不是删除加创建。
- 树间 entry 移动是源树删除、目标树新增，两棵树的 staging 各写一条。
- 树内 entry 到树外是内部删除、外部新增 Layout 条目，保留同一个 uuid 和 version；外部已有同 uuid 的 Layout 条目时 align 失败。反向是外部删除 Layout 条目、内部新增 entry。
- 删除只写 staging，树的 version 由 `track` 提交。
- `--rename` 和 `--break` 用树的 `TreeStatus`。
- `--restore-delete` 和 `--restore-move` 只作用于树内单个 entry。
- align 的树 staging 写 `TreeStaged`，由 `rola undo` 回退。
- 树到树移动本轮支持。
- align 只写 staging，不自动提交树 version。

## Decisions

| Decision         | Value                                                                                                        | Why                                                     |
| ---------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| 名字             | `entry`                                                                                                      | 用户定了 entry；和 Layout 的条目同词，和 symlink 不撞名 |
| 记录位置         | 树的 node 和 structure，不写 Layout entries                                                                  | 用户要求树内条目不在 Layout                             |
| entry 数据       | `EntryRecord`，含 `Uuid`、kind、owner、version、description、preference、projection                          | 完整版本语义和投影都需要                                |
| 节点 kind        | `Entry = 4`，`RLTN` 保持 v1                                                                                  | frame 未变；旧构建拒绝 kind 4，旧树仍可读               |
| 版本约束         | entry 的 version 不能是根版本，projection 不能是零 key                                                       | 根版本没有内容，零 key 不是合法内容 key                 |
| pinned 描述      | tree target 的记录另存 pinned 版本的 description key                                                         | 根节点带版本的描述，工作区无法重建，否则永远比不中      |
| 树的内容变化     | entry 的任何字段变化都改变节点和树 version                                                                   | 用户要求 uuid 和 version 的变化记作树内容变化           |
| 重复 entry       | 同一 `Uuid` 可在同一棵树里出现多次，各自 pin                                                                 | 用户要求同一版本可多次签入                              |
| 写回目标         | 版本命令只写 staging，树 version 由树根的 `track` 提交                                                       | Q1 A                                                    |
| track 范围       | 已有 entry、树内普通文件；普通目录的嵌套 entry 放第二阶段                                                    | Q2 B                                                    |
| track 路由       | `names_tree` 只把树根放进 tree slot，树内路径走 entry 流程                                                   | S5 实测；现有用例只锁树根                               |
| 嵌套 tree target | 本轮支持 `track` 进入 tree target，创建子版本并更新父 entry                                                  | Q3 B                                                    |
| 子版本写入器     | `entry::rebuild_above` 复用 `write_file_version`，从内向外建子版本；S11 复用                                 | 已验证可整块做                                          |
| 刷新命令         | `rola tree refresh-entries`，`sync --down-only` 调同一趟                                                     | Q4 A                                                    |
| sync 开关        | `--skip-tree-entries`                                                                                        | Q4 A                                                    |
| 刷新深度         | 递归进入 tree target，用 visited set 和深度上限防环                                                          | Q3 B 和“避免循环依赖”                                   |
| 刷新子版本       | 当前账号作 creator，message 固定为 `refresh entries`；没有账号时拒绝需要建子版本的支                         | 刷新不打开编辑器，但子版本仍需要一个 creator 和 message |
| hold/giveup      | 非 force 的 `giveup` 检查所有 occurrence；`--force` 可越过 version 和 `Changed`，永不越过 holder             | Q5 和 Q10 B                                             |
| 命名输出         | `ls-tree` 用 `160000 entry <uuid>@<version>`，symlink 保持 `120000 link <target>`                            | Q6                                                      |
| init 与移动      | `tree init` 折叠，`fs-ops mv`/`cp` 双向都做                                                                  | Q7                                                      |
| cp uuid          | 默认新 uuid；`--keep-uuid` 保持源 uuid，树外到树外报错                                                       | Q7 和 Q11 B                                             |
| mv uuid          | 始终保持 uuid，不提供 `--keep-uuid`                                                                          | Q11 B                                                   |
| U/V 记录         | staged structure 旁边加 `.rola-tree/staging/entries`                                                         | Q9 A                                                    |
| status JSON      | `kind: "entry"`，加 `uuid`、`version`、`target_kind`                                                         | Q8 A                                                    |
| 退出码           | 复用 `EC_ERR_TREE_FAILED`、`EC_ERR_SYNC`、`EC_ERR_FS_OPS_ARGUMENT`、`EC_ERR_FS_OPS_FAILED` 和 `EC_ERR_ALIGN` | 没有需要新字节的可分支失败                              |
| 循环             | version 引用天生无环；拒绝 entry 指向自己或祖先树的 `Uuid`                                                   | 防止刷新自指和无限增长                                  |
| 生成文件         | C 头文件和 C# binding 只由 `cargo dev export-lib` 生成                                                       | 项目规则禁止手改生成文件                                |
| align 范围       | 只处理树内 entry；普通文件由 `tree add`、`track` 或 `fs-ops` 处理                                            | 普通文件没有 uuid 和 version                            |
| align 树内移动   | entry move，保留 uuid 和 version；不是删除加创建                                                             | 用户确认                                                |
| align 树间移动   | 源树删除，目标树新增，两棵树各写 staging                                                                     | 用户确认                                                |
| align 树↔外      | 外部 Layout 条目增减，内部 entry 创建删除，保留同 uuid；外部已有同 uuid 时失败                               | 用户确认                                                |
| align 删除/提交  | 只写 staging，树 version 由 `track` 提交                                                                     | Q1                                                      |
| align rename     | `--rename` 和 `--break` 用树的 `TreeStatus`；restore 只作用于单个 entry                                      | 用户确认                                                |
| align journal    | `TreeStaged` 带 structure、conflicts 和 U/V                                                                  | 复用 `plan-path-commands`                               |
| align 树到树     | 本轮支持                                                                                                     | 用户确认                                                |

## Steps

### S1. 增加 EntryRecord 和 EntryKind::Entry

- **Files**: `modules/tree/src/structure.rs:16`, `:78`, `:202`, `:272`, `:390`, `modules/tree/src/lib.rs:31`
- **Change**: `EntryKind` 增加 `Entry = 4`。新增 `EntryRecord`，字段是 `id`、`kind`（`rorolala_layout::EntryKind`）、`owner`、`version`、`description`、`preference`、`projection`，实现 `data()` 和 `of()`。`TreeEntry` 增加 `record: Option<EntryRecord>` 和 `TreeEntry::entry`、`record()`。`TreeStructure::build` 和 `validate_entry` 接受 entry，按 file 的父规则处理。`content_keys` 加入 file target 的 `projection`；tree target 的根 key 由 node 遍历跟随。serde 形状平铺 record 的字段：`kind: "entry"`、`uuid`、`version`、`target_kind`、`owner`、`description`、`preference`、`projection`。补 round-trip、父冲突和 content_keys 测试。
- **Verify**: `cargo ci test -p rorolala-tree`
- **Status**: done 2026-12-11

### S2. 编解码 entry 节点

- **Files**: `modules/tree/src/node.rs:38`, `:60`, `:111`, `:156`, `:390`, `:537`, `:775`, `:843`, `:877`, `:941`, `:966`, `book/vcs-knowledge/tree.md:30`
- **Change**: `NodeEntryKind` 增加 `Entry { record: EntryRecord }`。`entry_kind`、`mode`、`storage`、`node`、`target`、`flat` 增加 entry 分支。`put_entry`/`take_entry` 写入和读取上面的字节形状。`decode` 拒绝根版本、零 projection、未知 target kind 和未知 flag。`push_entries`、`Built`、`insert_built`、`build_node` 支持 entry。保留 `VERSION = 1`。更新 book 的字节说明。
- **Verify**: `cargo ci test -p rorolala-tree`，`cargo ci doc`
- **Status**: done 2026-12-11

### S3. 让 scan、status 和 merge 认识 entry

- **Files**: `modules/tree/src/scan.rs:48`, `modules/tree/src/tree.rs:325`, `modules/tree/src/status.rs:123`, `:189`, `modules/tree/src/merge.rs:26`, `src/write/track.rs:2416`, `src/write/ownership.rs:1208`
- **Change**: `scan` 增加 entry map 参数（或 `&TreeStructure`），file target 用 `projection` 验证，tree target 用子结构根 key 验证。`compare_nodes` 在通用的 kind 不匹配分支之前处理 Entry 与 File、Entry 与 Directory，报告为 `Modified` 且 kind 为 `Entry`。`merge` 按 `TreeEntry` 相等处理 entry，补测试。更新所有 `Tree::scan` 调用点。本步只做状态和读取。
- **Verify**: `cargo ci test -p rorolala-tree`，`cargo ci test -p librorolala`
- **Status**: done 2026-12-11

### S4. 增加 entry 解析、写回和 U/V 记录

- **Files**: 新增 `src/write/entry.rs`，`src/write/mod.rs`，`modules/tree/src/staging.rs:91`, `:164`, `:281`, `modules/tree/src/consts.rs:18`
- **Change**: 增加 `Position`、`Located`、`locate`、`write_back`、`projection_of`。`locate` 先查 Layout，再查最近的树和 staged 结构里的 entry；tree target 内部按 Q3 递归，用 visited set 防环。`write_back` 在 `Staging::lock` 保护下替换 staged 结构里的 entry，写回 staging，并写入 U/V 记录。增加 `EntryUpdate` 和 `Staging` 的 `entry_updates`、`write_entry_updates`、`record_entry_update`；`STAGED_ENTRIES = "entries"` 放在 staging 目录里；`clear` 一起删除。写 staged 结构后按 recorded 与 staged 的差异重算记录，所有写 staging 的路径共用这个 helper。`projection_of` 从 version 经 variant 的 `storage_hash` 得到投影 key。增加 entry occurrence 遍历，供 S14 和 S15 使用。
- **Verify**: `cargo ci test -p librorolala`，`cargo ci test -p rorolala-tree`
- **Status**: done 2026-12-11（提交 `5ed55908`）。`write_back` 只写树直接持有的 entry，嵌套 position 以 `Precondition` 拒绝，等 S5／S11 的子版本写入。

### S5. 让 track 作用于 entry、树内普通文件和 tree target

- **Files**: `app/cli/rola/src/cmd_track.rs`, `src/write/track.rs:2335`, `:1998`, `src/write/entry.rs`, `modules/tree/src/staging.rs:91`
- **Change**: `names_tree` 收窄成只把树根放进 tree slot；树内路径改走 entry 流程。`Changed` 增加「树内位置」（Tree + 相对路径），`prepare` 加 entry 分支并需要 store/index/runtime，`place_of` helper 放在 `prepare` 旁边，嵌套位置的记录从 pinned 版本里读；`enumerate` 不变。`commit` 写完 version 后走 `entry::write_back`，不走 Layout batch。file target 的 entry 以 entry 的 version 为 base 创建新 version，更新记录和 `projection`，记 `V`。路径是树内普通文件时，创建新 `Uuid`、version 和 entry，记 `U <path> - <uuid>`。路径是 tree target 的 entry 时，用 S5 抽出的 `rebuild_above`（在 `src/write/entry.rs`，复用 `write_file_version`，storage 取新根节点 key）从内向外建子版本，更新父 entry 的 version 和 `projection`，记 `V`；子版本先写 index，失败时父 entry 不变。树内普通目录本轮不创建新 entry。树根仍走 `commit_tree`。
- **Verify**: `cargo ci test -p librorolala`，集成用例：树内 `track` 普通文件后 `tree ls-tree` 出现 entry，`tree status` 出现 U 记录；tree target 内 `track` 后父 entry 记 V
- **Status**: done 2026-12-11。子块 1 到 3 完成：子版本写入器是 `entry::write_inside`；`names_tree` 和 `trees_named` 只把树根当树，树内路径走 entry 流程；`prepare` 用 `place_of`，`commit` 之后由 `entry::write_position` 写回 staging。`tests/cli` 覆盖树内普通文件的 U 和 V；tree target 的 V 用例在 `src/write/track.rs` 的单元测试，因为 CLI 还没有创建 tree target entry 的命令（S8 和 S10）。

### S6. 让 retrack 作用于 entry

- **Files**: `app/cli/rola/src/cmd_retrack.rs`, `src/write/retrack.rs:1846`, `:1790`, `:2483`, `src/write/entry.rs`
- **Change**: `locate` 返回 Entry 时，`retrack` 的目标 version 或目标 entry 写进记录和 `projection`，写回 staging，记 `V` 或 `U`。普通树内路径仍走 `tree_above`。`--only-index`、`--deny-jump`、`--fork` 的语义按 entry 的 version 生效。entry 的 upstream 条目按 `Uuid` 从本地 Layout 或 Vault 缓存副本里读。
- **Verify**: `cargo ci test -p librorolala`，集成用例
- **Status**: done 2026-12-11。`retrack_path` 在 `tree_above` 之前用 `entry::locate` 识别树内位置。版本目标复用 chain、远端 bring 和 `--deny-jump`；entry 目标从本地 Layout 或 Vault 缓存副本按 `Uuid` 读取；fork 换新 `Uuid`。记录经 `entry::write_position` 写回 staging，默认把目标版本的工作区内容写回（文件内容或整棵子树），`--only-index` 只动记录，脏工作区要求 `--force`。嵌套位置由 `write_inside` 建子版本，message 固定为 `retrack entry`。目标类型与位置类型不同时拒绝。`src/write/retrack.rs` 新增 5 条单元测试，`tests/cli` 的 `tree_entries` 新增 8 项检查。

### S7. 让 tweak、cut、collapse 作用于 entry

- **Files**: `app/cli/rola/src/cmd_tweak.rs:333`, `cmd_cut.rs:218`, `cmd_collapse.rs:218`, `src/write/tweak.rs:2297`, `:2417`, `src/write/cut.rs:297`, `src/write/collapse.rs:331`
- **Change**: 把 `tree_above(...).unwrap_or(path)` 换成 `locate`。三条命令的链操作以 entry 的 version 和记录为起点，结果写回记录和 `projection`，再写回 staging。uuid 变化记 `U`，version 变化记 `V`。普通树内路径保持现状。upstream 条目按 `Uuid` 读。
- **Verify**: `cargo ci test -p librorolala`，三个集成用例
- **Status**: done 2026-12-11。新增共享解析 `tweak::place_of`（Layout 优先，树内位置其次，普通树内路径回落到 `tree_above`），`chain_of` 改以 `Located` 为输入，`apply_with` 按位置写回：Layout 写 Layout，entry 经 `entry::write_position` 写 staging。file target 的工作区写回沿用原逻辑，只对 entry 跳过 Layout 缓存；tree target 用 `scan` 判脏后用 `put_back` 写回。`cut` 的新 `Uuid` 对 entry 也写 `U`，`Effect::Entry` 仍只记 Layout（entry 的 undo 等 S19）。嵌套位置的子版本 message 为 `adjust entry`、`cut entry`、`collapse entry`。CLI 和三个 C ABI 请求入口都走同一解析。`tests/cli` 的 `tree_history` 覆盖三条命令。

### S8. 让 bring 把条目带进树

- **Files**: `src/write/bring.rs:70`, `:1488`, `:2038`, `:2269`, `app/cli/rola/src/cmd_bring.rs`, `src/write/entry.rs`
- **Change**: 目的地落在树内时，landing 相对树根解析，检查树的 staged 结构和工作区，生成 `EntryRecord` 并写 staging，记 `U <path> - <uuid>`。记录取远端条目，`projection` 取 `bring_in` 已经读到的 store key。内容写进工作区，Layout 不新增条目。目标 `Uuid` 等于所在树或祖先树的 `Uuid` 时拒绝。`BringMode::RootTree` 不变。
- **Verify**: 集成用例：`rola bring <entry> <tree-path>` 后 `tree ls-tree` 出现 entry，`rola layout entries` 不变
- **Status**: done 2026-12-13（提交 `32a2fed2`）。`Wanted` 新增 `inside: Option<InsideTree>`，`resolve` 用 `Tree::locate` 按落点找最近的树并算出树内相对路径；`place_free` 读树的 staged 结构，落点本身、或路上任一非 `Directory` 的祖先都算 taken，`landing_taken` 照旧读工作区。`names_tree` 沿树根向上读 `.rola-tree` 的 local id 和 Layout 的 recorded id，命中就按 `Refusal::Known` 拒绝。`bring_in` 的树内分支把内容写进工作区（file 用 `extract_file`，tree target 用 `write_worktree`，不写 `.rola-tree` 和 baseline），再用 `entry::write_back_projecting` 把记录写进 staging，`projection` 用 `store_of` 已经读到的 key；Layout 不新增条目。为此 `entry.rs` 新增 `write_back_projecting`，`write_back` 改为它的包装。`src/write/bring.rs` 新增 3 条单元测试（树内落点端到端、staged 结构占位被拒、自指／祖先 uuid 被拒）。CLI 集成用例未加：`tests/cli` 没有可用的 Vault fixture，`bring` 需要一个跟踪过的 Vault，而现有用例都绕开 Vault 造内容；库测试覆盖的是命令走的同一对函数（`resolve` + `bring_in`），两个前端入口（`cmd_bring`、`BringRequest::run`）都走它。

### S9. 让 fs-ops mv 和 cp 处理树内 entry

- **Files**: `app/cli/rola/src/cmd_fs_ops/mv.rs:436`, `app/cli/rola/src/cmd_fs_ops/cp.rs:326`, `:388`, `app/cli/rola/src/cmd_fs_ops.rs:438`, `:464`, `src/write/entry.rs`, `src/write/tree_init.rs:176`, `app/cli/rola/i18n/cmd_fs_ops.yml`
- **Change**: 按下表实现 mv 和 cp。`mv` 始终保持 uuid，不接受 `--keep-uuid`。`cp` 默认给目标新 uuid，`--keep-uuid` 保持源 uuid；`--keep-uuid` 在树外到树外报错。源是 Layout 树条目时，`mv` 在确认没有 staged 工作后去掉 `.rola-tree` 标记和 staging，改为树内 entry；`cp` 保留源树，只复制内容和记录。目标是 layout 且源是 tree target 时，目标目录写 `.rola-tree`、baseline 和 local id，Layout 条目 kind 为 Tree；file target 只写文件。目标树写 staging 和 U 记录。目标 Layout 已有同一 uuid 时，需要新 Layout 条目的操作拒绝。
- **预备**: 两个 handler 不收资源，所以不在 handler 上注入 `ResVCSIndex`／`ResStorageSet`，改由库里的 `entry::Records::open(workspace)` 从路径自己定位的 Workspace 打开 Layout、index、store、runtime，`Scope` 由 `Records::scope()` 给出。`entry::places(records, from, to)` 一次读出源位置和落点位置，两端都不在树内时返回 `involves_tree() == false`，整件事交回原有的 Layout 计划。
- **Verify**: 集成用例：layout 到树、树到 layout、树到树、树内移动、cp 默认新 uuid、cp `--keep-uuid`、树外到树外报错
- **Status**: done 2026-12-13。`src/write/entry.rs` 新增 `InsideTree`（从 bring 挪来）、`tree_of`、`place_at`、`remove`（Layout 删条目，树内改 staged 结构并重算 U/V）、`create`（Layout 用 `batch.create_file`，树内走 `write_back`）、`mark_tree`（staging + baseline + local id）、`unmark_tree`、`Records`、`Places`、`places`。`cmd_fs_ops.rs` 新增 `read(held, from, to, verb)` 把 Records 和 Places 一次读好，mv 和 cp 共用；`touched` 和 `inside` 改成收 root。`mv` 在树参与时跳过 Layout 计划，按表把位置从一端搬到另一端，并处理标记：Layout 树条目进树前要 `Tree::pending()` 为假（否则 `FsOpsBlock::Staged`），进树后去掉 `.rola-tree`；树内 tree target 回到 Layout 时 `mark_tree`。另加两条拒绝：目标路径已被 Layout 命名（`Named`）、源目录下有条目而同进树（`Holds`，普通目录的 place per file 尚未实现）。`cp` 加 `--keep-uuid`（picker、completion、help），树参与时跳过 `plan_cp` 与 `rekey_trees`，按表写新 uuid 或保留源 uuid，保留的 uuid 已被 Layout 命名时 `FsOpsBlock::Uuid` 拒绝，树外到树外 `ErrorFsOpsKeepUuid`（退出码 110）。新增文案：`fs_ops.cp_help` 的 `--keep-uuid` 行、`fs_ops.complete.keep_uuid`、`fs_ops.err_keep_uuid_outside`、`fs_ops.err_keep_uuid_help`、`fs_ops.err_blocked_staged`、`fs_ops.err_blocked_holds`、`fs_ops.err_blocked_uuid`。`tests/cli` 新增 `tree_moves` 场景 33 项检查，套件 894 项全过。`rm` 不在本步范围内：树内 place 的删除仍由 `tree remove` 做。

| 操作 | 源     | 目标   | 默认                                            | `--keep-uuid`                          |
| ---- | ------ | ------ | ----------------------------------------------- | -------------------------------------- |
| `mv` | layout | tree   | Layout 条目消失，树内新增 entry，uuid 不变      | 不接受                                 |
| `mv` | tree   | layout | 树内 entry 消失，Layout 新增条目，uuid 不变     | 不接受                                 |
| `mv` | tree   | tree   | entry 路径移动，uuid 不变                       | 不接受                                 |
| `mv` | layout | layout | 现有 Layout 移动，uuid 不变                     | 不接受                                 |
| `cp` | layout | tree   | 树内新增 entry，新 uuid，沿用源 version 和记录  | 保持源 uuid                            |
| `cp` | tree   | layout | Layout 新增条目，新 uuid，沿用源 version 和记录 | 保持源 uuid，Layout 已有该 uuid 时拒绝 |
| `cp` | tree   | tree   | 树内新增 entry，新 uuid，沿用源 version 和记录  | 保持源 uuid                            |
| `cp` | layout | layout | 现有 cp 行为，新 uuid                           | 报错                                   |

### S10. 让 tree init 把 Layout 条目折叠成 entry

- **Files**: `src/write/tree_init.rs:92`, `:176`, `app/cli/rola/src/tree/cmd_tree_init.rs`
- **Change**: 有 version 的 Layout 条目生成 entry，保留 `Uuid`、记录和投影 key；没有 version 的条目保留为普通文件。子目录本身是有 `.rola-tree` 的树条目时，只有它没有 staged 工作时才去掉标记和 staging，生成 tree target 的 entry；有 staged 工作时拒绝，先让用户提交子树。删除对应的 Layout 条目。staging 写 U 记录。
- **Verify**: 集成用例：`tree init --force` 后 `tree ls-tree` 出现 entry，`rola layout entries` 不再列出这些条目
- **Status**: done 2026-12-13。`TreePlan.collapse` 改成 `Vec<(Uuid, LayoutPath, MutableData)>`，并新增 `TreePlan.staged`：第一个有 staged 工作的子树。`plan` 先收树条目再收其余条目，树条目下的路径归那棵树，不进折叠；没有 version 的树条目留在折叠之外，它持有的路径也同样留着。`init` 把条目写成 `TreeEntry::entry`（`EntryRecord::of` + `projection` 取 `read_storage` 的 key，树条目再加 root node 的 `pinned_description`），用 `Staging::write_staged` 带上 U 记录，写出结构之后才 `entry::unmark_tree` 去掉子树的标记和暂存区，最后删 Layout 条目。折叠逻辑抽到 `fold` 里（`init` 超出 100 行），结果装在 `Folded`。新增拒绝：子树有 staged 工作时 `Precondition`，CLI 侧是 `ErrorTreeInitStaged`（退出码 96，`EC_ERR_TREE_INIT_STAGED`）和 `tree.init.err_staged`／`err_staged_help`、`exit_codes.tree_init_staged`；`tree.init.confirm_collapse` 补上“和树”。`tests/cli` 新增 `tree_init_folds` 场景 26 项检查，套件 920 项全过；`librorolala` 442 全绿，`tree_init` 单测从 7 条到 10 条。

### S11. 增加 refresh-entries 命令

- **Files**: 新增 `app/cli/rola/src/tree/cmd_tree_refresh_entries.rs`，`app/cli/rola/src/tree.rs`，新增 `src/write/refresh.rs`，`app/cli/rola/i18n/cmd_tree.yml`
- **Change**: 新增 `rola tree refresh-entries`。读目标树的 staged 或 recorded 结构，对每个直接 entry 查本地 Layout 和 Vault 缓存副本里的 head version。不同则更新记录和 `projection`，写回 staging，记 `V`，并把新内容写进工作区。tree target 递归处理子结构和其中 entry，用 visited set 和深度上限防环，从内向外创建新子版本，复用 S5 的 `entry::rebuild_above`。子版本用当前账号作 creator，message 固定为 `refresh entries`；没有账号时拒绝需要创建子版本的那一支。不提交树 version。工作区被修改的 entry 报告 blocked，不覆盖。命令带 help、description、completion、renderer、failure 和退出码。
- **Verify**: `cargo ci i18n`，集成用例：本地 head 前进后刷新，entry version 更新且树出现 staged V 记录；嵌套 entry 刷新后父 entry 记 V
- **Status**: done 2026-12-13。新增 `src/write/refresh.rs`：`RefreshRequest { common, tree }` 走 `Common`，`run` 读 `layout_track` 指名的 Vault 的 fetched copy（`cached_copy`），一次 `Tree::status` 拿到工作区已改的路径，再递归刷新 `base_structure`（staged 优先）。`refresh_structure` 逐条读 copy 的版本：文件不同则 `ensure`（版本不在 index 才 `pull_index`，内容靠 `extract_file`，失败再 `sources.bring`）、写工作区、`entry::write_back`；tree target 先递归进 pinned 结构，里面写过就跳过（外层已被新子版本重钉），没写就按 copy 的版本整棵写下来（`write_worktree`）。深度 ≥ 1 的写入走 `entry::write_position` 并用当前账号作 creator，没有账号则 `NoAccount`，且这个检查放在动工作区之前。visited set 用 projection，深度上限 `MAX_DEPTH`；被改的路径进 `blocked`，copy 里没有的进 `unknown`。`bring.rs` 的 `pull_index` 改成 `pub(super)` 并返回 `WriteError`。CLI 新增 `app/cli/rola/src/tree/cmd_tree_refresh_entries.rs`（help/description/completion/renderer/failure，退出码复用 94/95/99）与 `tree.help` 行、`tree.refresh_entries.*` 文案（2700 → 2711 键）。测试：`refresh.rs` 4 条单测（版本推进并写 V 记录、工作区被改则 blocked、嵌套位置没账号被拒且不动工作区、copy 里没有则 unknown），`librorolala` 446 全绿；`tests/cli` 新增 `tree_refresh_entries` 6 项（没跟踪保险库时 99、路径不在树内 95、命令列在帮助里），套件 926 全过。

### S12. 让 sync --down-only 刷新树内 entry

- **Files**: `app/cli/rola/src/cmd_sync.rs:70`, `:105`, `:168`, `src/write/sync_apply.rs`, `src/write/refresh.rs`, `app/cli/rola/i18n/cmd_sync.yml`
- **Change**: 增加 `--skip-tree-entries`，加入 picker、help、completion 和 i18n。方向包含 down 时，在 Layout 交换之后对本地每棵有路径的树跑 S11 的刷新。`--dry-run` 只报告。`--skip-tree-entries` 跳过整趟。被修改的 entry 按 `Blocked` 报告，不覆盖。
- **Verify**: `cargo ci i18n`，集成用例：`sync --down-only` 刷新，`--skip-tree-entries` 不刷新
- **Status**: done 2026-12-13。`cmd_sync.rs` 新增 `--skip-tree-entries`（picker、help 行、completion、i18n 键），`StateSync.tree_entries` 记它；`Skip` 保持三个 bool（第四个会让 clippy 拦）。方向不是 `Up`、不是 `--dry-run`、也没给 `--skip-tree-entries` 时，carry 与 journal 完成之后对 Layout 里每个 kind 为 Tree 且有路径的条目跑一遍 `RefreshRequest`（`refresh_trees`），用一条安静的 `Progress`；结果并进 `ResultSyncDone.refreshed` 和 `refresh_blocked`，文案是 `sync.result_refreshed`、`sync.result_refresh_blocked`。单个树刷新失败只记一行，不让整趟失败。集成用例没做：`tests/cli` 没有可用 Vault，`sync --down-only` 需要真的跟踪并取回过保险库（S8 的 Status 记过同一件事）；CLI 侧只加了「帮助里列出这个开关」一项（套件 927 项）。刷新本身由 S11 的 4 条单测覆盖。

### S13. 让传输、GC 和存在性检查跟随 entry

- **Files**: `src/write/sync.rs:746`, `:775`, `src/write/sync_apply.rs:695`, `:871`, `:911`, `src/fetch.rs:551`, `src/gc.rs:305`, `:341`, `modules/status/src/existence.rs:192`, `src/storage_read.rs`
- **Change**: `chain_store_keys` 递归收集 entry 的 version 链、file 投影和 tree 投影的节点，用 seen 集合防环。`TreeReader::node_keys` 跟随 tree target 的 `projection`。`bring_tree_inside` 为 entry 请求内容。`receive_tree` 和 `write_worktree` 写 entry 的投影，`remove_stale` 删除 entry 命名的旧内容但保留未跟踪工作。GC 的 `expand` 对 file target 展开内容，对 tree target 展开节点，并把 entry 的 version 加入 index 队列。
- **Verify**: `cargo ci test -p librorolala`，集成用例：带 tree target entry 的树在新 store 里可完整取回
- **Status**: done 2026-12-14（提交 `cc3279fa`）。`TreeReader::node_keys` 跟随 tree target 投影。`chain_store_keys` 改成 `Collected` 的 `chain`/`tree` 互递归（`Box::pin` 断环，`seen_keys`/`seen_versions` 两个集合）：每个 entry 记录走它 pin 的 version 链（展开 gate 与主链一致），tree 投影的节点由 `node_keys` 带上、内容递归读子结构。`fetch.rs` 新增 `Sources::bring_structure`（递归 `bring_tree` 每个投影再收 content keys 一次 bring），`bring_tree_inside`、`refresh.rs`、`bring.rs` 四处写回前的 content bring 全走它。`write_worktree` 去掉 WORKAROUND，tree target 递归写投影结构。`remove_stale` 加 store/runtime：projection 变了的 tree target 递归删旧不删未跟踪，消失的 tree target 按旧投影命名的路径删净后再 `remove_dir`；`same_shape` 让 tree↔file pin 互换走 gone 分支。GC `expand` 把 `record.version()` 按 kind 入 index 队列（`live_of_project` 传空队列）。existence 的 `expand` 用递归 `contents_of`（seen 防环）把 tree target 的投影算进 contents/missing，投影读不出则不 held。单测 4 条（node_keys 投影跟随、chain 收集、新 store 整棵写回、GC pin 链保活、existence 投影检查，共 5 条含 carry-out）；`librorolala` 449、`rorolala-tree` 86、`rorolala-status` 42 全绿；`it-cli` 927 全过。CLI 集成用例仍缺 Vault fixture（S8 记过），验证用库级「新 store 完整取回」单测代替。`src/storage_read.rs` 无需改动（`tree_structure` 的 entry 行为留 S16）。

### S14. 让 hold 和 giveup 看到同 UUID 的所有出现

- **Files**: `src/write/ownership.rs:295`, `:324`, `:380`, `:1143`, `:1172`, `app/cli/rola/src/cmd_ownership.rs`, `modules/workspace-analyze/src/tree_diff.rs`
- **Change**: `Wanted` 携带 `Uuid` 和全部 occurrence（Layout 路径、树内 entry，含嵌套 tree target）。occurrence 从树的 staged 结构读，没有 staged 结构时读 recorded。`expand` 命中 entry 时返回 entry 的 `Uuid`，树内普通文件仍折叠成树；目录命中的树内普通文件折叠成树，目录下每个 entry 另加自己的 `Uuid`。非 force 的 `giveup` 对每个 occurrence 检查 version 和工作区干净，任何一个有修改就报 `Changed`；`--force` 可越过 version 和 `Changed`，永不越过 holder。`hold` 只检查被命名 occurrence 的 version。`apply` 成功后把新 owner 写进每个 occurrence 的 staging。拒绝和报告带上 occurrence 路径。
- **Verify**: `cargo ci test -p librorolala`，集成用例：同一 UUID 在 Layout 和两棵树里，非 force 的 giveup 发现其中一处修改时拒绝；`--force` 越过修改但 holder 仍检查
- **Status**: done 2026-12-14（提交 `da986efd`）。`Wanted` 变成 `path`（被命名处）+ `id` + `occurrences` + `named`；`Occurrence` 携带显示路径、`entry::Position`、version 和（树内时）`EntryRecord`。`expand` 对树内命中不再一律折叠成树：树根命中仍是树本身（直接命名），树内路径原样保留给 plan 解析；折叠改由 `target_of` 做，端到端行为不变。`plan` 按 `Uuid` 分组（`push_named` 保序去重）：`target_of` 先 `entry::locate`（命中 entry 返回 entry 的 `Uuid`），未命中且在树内的普通路径折叠成树；目录名下 `beneath` 把树内 position（`entry::occurrences` 含嵌套）按前缀扫进来，每个 entry 另加自己的 `Uuid`。`occurrences_of` 收集同一 `Uuid` 在本地 Layout 与每棵 Layout 树的全部 occurrence（staged 优先、递归嵌套）。`settled` 对 hold 只查被命名 occurrence 的 version；对非 force 的 giveup 查全部 occurrence 的 version（不符报 `Version`）与工作区干净（不符报 `Changed`）；`--force` 越过两者，永不越过 holder。干净判定：Layout 走 `diff.modified` 与 `tree_changed`，entry 用 `content_matches`（file target 比 fingerprint 与 projection，tree target 按 `bring_entry_tree` 的 scan 比投影结构）。`tree_changed` 的 staged 判定放宽为 `beyond_owners`（仅 owner 字段的 staged 变化不算工作，owner 是 Vault 答案的缓存），否则 hold 回写 staging 后 giveup 会被自己挡住。`apply` 成功后 `write_owners` 对每个 entry occurrence 经 `entry::write_position` 把新 owner 写进树的 staging（message `hold entry`/`giveup entry`，嵌套建子版本），Layout occurrence 仍写 fetched copy。`Item` 与 CLI `OwnershipItem` 加 `occurrences`，拒绝和报告带 occurrence 路径。`modules/workspace-analyze/src/tree_diff.rs` 无需改动（entry 的工作区干净用树自身内容比对，TreeDiff 的 entry 变化归 S15）。单测 3 条：同一 `Uuid` 在 Layout 和两棵树里时非 force 的 giveup 指名拒绝修改处、`--force` 越过修改但 holder 仍检查、hold 只查被命名 occurrence 的 version、目录名扫入树内 position；`librorolala` 452、`rorolala-tree` 86、`rorolala-status` 42 全绿，`it-cli` 927 全过。CLI 集成用例仍缺 Vault fixture（S8 记过），验证用库级单测。

### S15. 让 status 呈现 entry

- **Files**: `modules/tree/src/status.rs:123`, `modules/workspace-analyze/src/tree_diff.rs`, `app/cli/rola/src/cmd_status.rs:1033`, `:1149`, `:1255`, `app/cli/rola/src/tree/cmd_tree_status.rs`, `cmd_tree_ls_tree.rs:64`, `:261`, `cmd_tree_diff_stat.rs`, `modules/rola-sharp/TreeScope.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/TreePanel.cs:1314`, `app/cli/rola/i18n/cmd_status.yml`, `cmd_tree.yml`
- **Change**: 工作区 `status` 逐条列出树内 entry 的 staged 和 unstaged 变化，kind 为 `entry`，带 `Uuid`、`version`、`target_kind` 和 U/V。`status <entry 路径>` 解析到 entry 并显示该条目的 owner 和版本链。`tree ls-tree` 用 `160000 entry <uuid>@<version>`。`TreeDiff` 增加 entry 变化。Desktop 把 entry 当叶子显示并加 entry 标记。JSON 形状按 Q8 A 定。
- **Verify**: `cargo ci i18n`，集成用例，`cargo ci dotnet-check`
- **Status**: done 2026-12-14（提交 `fb3b8604`）。`Change` 增加 `record`（`#[serde(flatten)]`，与 `TreeEntry` 同形：`uuid`/`version`/`target_kind` 等）和 `update`（`EntryUpdate`，U/V 带前后值，版本写成 `blake3:<hex>`）；`compare` 的 entry 分支、`gained`/`removed`/rename 填充两者，规则与 `updates_between` 一致（消失的位置不写 update，新位置记 U 且旧为 `-`）。工作区 `status` 的 `tree_reading` 把每棵树 TreeStatus 的 entry 变化逐条收成 `StatusEntryRecord`（`kind: "entry"`、path、staged、change、`uuid`、`version`、`target_kind`、`update`），`emit_status` 以 `kind: "entry"` 流式输出（Q8 A），人类渲染加 entries 块（`status.header_entries`）。`status <entry 路径>`：`position_of` 用 `entry::locate` 解析位置，`found` 画 owner（本地 Layout 同 `Uuid` 优先，否则 entry 记录；`status.entry_owner`）与版本链（复用 lookback，`ResultVcsIndexLookback.owner`）；`status_tree_file` 只拒普通树内文件。`tree ls-tree` 的格式 S5 已做，本步补文档（`:64`）。`tree status` 与 `diff-stat` 的行带 entry 信息（uuid@version、U/V）。`TreeDiff` 增加 `entries: Vec<EntryChange>`（含 `EntryMove`）：walk 不读树内，由带树 crate 的读方填充，与 `trees_modified` 同模式；本步的工作区列表走 `tree_reading` 的同一批 TreeStatus（一次读）。Desktop：`Leaf` 带 `Kind`，entry 行加 `· entry` 标记（叶子行本来就是叶子）。`modules/rola-sharp/TreeScope.cs` 无需改动（`TreeChange` 已带 `Kind`；entry 的 uuid/version 等 ABI 访问器归 S16）。i18n +2 键（2716）。单测 1 条（Change 的 entry 形状，含 U/V）；`tree_entries` 集成加 3 项检查（tree status JSON 的 entry 记录、工作区 status 的 entry 行、`status <entry 路径>` 不再拒绝）。`cargo ci dotnet-check` 通过。通过 `Uuid` 命名一个只在树内出现的 entry 仍走 Layout 候选（本轮只做了路径命中）。

### S16. 扩展 C ABI 并重新生成绑定

- **Files**: `src/lib.rs:298`, `:306`, `:314`, `tests/ffi-c/` 的树用例，生成的 C 头文件和 `modules/rola-sharp/RorolalaBinding.cs`
- **Change**: `TreeEntry::kind` 返回 `entry`。增加 `entry_target_kind`、`uuid`、`version`、`owner`、`description`、`preference` 访问器。只通过 `cargo dev export-lib` 生成头文件和 C# binding，不手改生成文件。补 C 用例的行为检查。
- **Verify**: `cargo ci integration-test`，`cargo dev export-lib`，`cargo ci generated`
- **Status**: done 2026-12-15（提交 `9b3304c4`）。`src/lib.rs` 增加 `TreeEntry` 的 `entry_target_kind`、`uuid`、`version`、`owner`、`description`、`preference` 访问器，`kind()` 仍答 `entry`，`storage_read.rs` 的文档注明空答案；`tests/ffi-c/src/main.rs` 的 fixture 扩到 5 个路径（普通文件、file target、tree target 及树内普通文件），`test.c` 核对 UUID、64 位十六进制 version、owner、description、preference 与空答案；`tests/ffi-c/Cargo.toml` 补上缺失的 `rorolala-utils-constants`，`tests/Cargo.lock` 随之更新。`cargo dev export-lib` 重新生成 `build/lib/rorolala.h` 与 `modules/rola-sharp/RorolalaBinding.cs`，`cargo ci generated` 通过。本机用 clang 临时接好头文件和 import library 实跑 `ffi-tree`，3 个问题全部通过，临时文件已删除；集成套件在 Windows 和 musl 上仍跳过 `ffi-c`。ABI 版本保持 `10300`：政策要求小版本 bump，但 `98dadd4a` 之后没有 bump 过，计划也未要求，留待用户决定。

### S17. 更新文档和 changelog

- **Files**: `book/vcs-knowledge/tree.md`、`modules/tree/README.md`（边界变化时）、`dev/CHANGELOG-DETAILS.md`
- **Change**: 记录 kind 4、entry 记录、U/V staging、投影、刷新、cp/mv 和所有权规则。changelog 用 `cargo changelog` 写。
- **Verify**: `cargo ci generated`，`cargo changelog`
- **Status**: done 2026-12-15（提交 `9b3304c4`）。`book/vcs-knowledge/tree.md` 记录 kind 4、entry 记录、U/V staging、投影与 scan、刷新、`fs-ops` 和所有权；`modules/tree/README.md` 的边界未变。`cargo changelog` 写入 12 条 S1 到 S4、S8 到 S16 的 feature entry 并重生成 `CHANGELOG.md`，`cargo ci generated`、`cargo changelog write-reset/write/render-summary` 通过。核对时记下的漂移（S1 到 S3 已在 `main`、kind 4 的 description 位、S10 的普通文件说法、`status --json` 的 `update` 形状）以现行代码为准。align、rename 和 journal 的文档与 changelog 留给 S21。

### S18. 让 align 按树内结构读路径

- **Files**: `src/write/align.rs:616`, `:1147`, `:1382`, `:1907`, `:2105`, `:2221`, `src/write/entry.rs`
- **Change**: `settle_outcome` 对树内路径不再只靠 `find_tracked_tree` 和外层 `TreeDiff`。它读树的 staged 或 recorded 结构和树的 `TreeStatus`，只处理 entry；树内普通文件返回 `NotAnEntry`。外层 `TreeDiff` 只用于树外 Layout 路径。`select`、`delete`、`rename`、`assert_move` 和 `restore_move` 按这个 reading 判定。
- **Verify**: `cargo ci test -p librorolala` 的新单元测试覆盖树内 entry、树内普通文件被拒绝、树外路径和嵌套 tree target
- **Status**: done 2026-12-15。`target_of` 先把 Layout 路径和树根留在外层，严格位于树内的路径读树的 staged 结构，没有 staged 时读 recorded 结构，再由 `TreeStatus` 与 `entry::record_at` 命中 entry，或由 `rename_in` 命中 reading 发现的移动；树目录或标记缺失时回落到 `Target::Layout { tree: Some(..) }`，让整棵树仍由外层处理，`main/a.psd --restore` 照旧恢复整棵树（单测 `a_path_inside_a_lost_tree_restores_the_whole_tree`）。普通树内文件以 `NotAnEntry` 拒绝，CLI 映射为 `ErrorAlignNotEntry` 并复用退出码 `221`，不再落入 `restore_tree_file` 的普通文件分支。`--delete`、`--rename`、`--break`、`--move`、`--restore-move` 和恢复模式按 `EntryTarget` 分发，`entry::place`/`place_free` 负责移动落地。单测覆盖树内 entry 的读取、删除、内容恢复、嵌套 pinned tree 里的位置、tree target 自身与整树恢复，以及树内和根树普通文件被拒；原有整树和目录恢复测试保留。E2E 后：扫描改传记录或暂存的完整位置（含嵌套），`tree add`/`track`/`tweak`/`retrack`/`ownership`/`status`/`diff-stat` 都走同一读取；树目录或标记丢失的回落保留；entry 路径的忽略规则生效；见 `## E2E 自测`。

### S19. 让 align 处理树内删除和跨树移动

- **Files**: `src/write/align.rs:1907`, `:2221`, `:2319`, `src/write/entry.rs`, `modules/tree/src/staging.rs`, `src/write/tree_remove.rs`, `app/cli/rola/src/cmd_align.rs:324`
- **Change**: `--delete` 对树内 entry 移除 entry 并重算 U/V。`--move` 按 `## align 边界` 的表处理树内到树外、树外到树内、树内和树到树：entry 保留 uuid 和 version；树内 entry 移到树外时外部新增同 uuid 的 Layout 条目，外部已有该 uuid 时拒绝；目标 tree target 写 `.rola-tree`、baseline 和 local id。树内普通文件不进入这些分支。align 的 journal 写 `TreeStaged`，带 structure、conflicts 和 U/V 的前后状态。
- **Verify**: 集成用例覆盖用户审计的三个例子：外部删除树内 entry、树内 entry 移到树外、移动断言成功；再加树外移入、树到树、外部 uuid 冲突和普通文件被拒绝
- **Status**: done 2026-12-15。`--delete` 从 staging 移除 entry 并重算 U/V，不提交树 version；`--move` 覆盖树内、树到树、树到 Layout 和 Layout 到树，entry 保留 `Uuid` 与 version；tree target 离开树时写 `.rola-tree`、baseline 和 local id，Layout 树进入树时去掉标记和暂存区。目标所在的树从落点父目录解析，所以带着 `.rola-tree` 移进树的 Layout 树仍被认成树内位置；目标已有同 `Uuid` 的 Layout 条目时以 `Move { kind: Tracked }` 拒绝并指名该路径。`write_staged` 在 staged 等于 recorded 时清掉结构、U/V 和暂存区；journal 新增 `TreeStaged`，`cmd_align` 在成功路径为每棵受影响的 Layout 树记录前后 staging 状态，undo 的 standing 检查与反向恢复都处理它，`history_read` 映射为 `tree_staged`，C# 记录补上该 kind。单测覆盖删除、跨树和跨形态移动、UUID 冲突、journal 的往返与恢复；`tests/cli` 的 `tree_align` 覆盖用户审计的三个例子、树外移入、树到树、UUID 冲突和普通文件拒绝。E2E 后：`tree add` 也走 `write_staged` 清空等值暂存；`--restore-move` 先检查工作再改 staging；fs-ops 嵌套移动在动手前拒绝；`tree rm` 树目标需 `--recursive`；journal 记录路径下的文件；见下节。

### S20. 让 align 的 rename、break 和 restore 处理树内路径

- **Files**: `src/write/align.rs:1623`, `:1696`, `:2105`, `:2172`, `:2319`, `modules/tree/src/status.rs`, `src/write/tree.rs`
- **Change**: `--rename` 和 `--break` 对树内 entry 移动用树的 `TreeStatus` 的 rename 判定，确认或撤销树 staging 里的移动。`--restore-delete` 和 `--restore-move` 对树内 entry 只恢复这个 entry，不再把 `RestoreDelete` 路由到整棵树。`write_tree_entry` 和 `restore_tree` 增加 entry 分支：file target 写 `projection` 的内容，tree target 写子结构。树内普通文件不进入这些分支。
- **Verify**: `cargo ci test -p librorolala`；树内 entry 的 rename、break、restore-delete、restore-move 的集成用例；普通文件被拒绝
- **Status**: done 2026-12-15。`TreeStatus` 的 rename 检测扩展到 position 移动：同一记录配到新增路径，file target 用 projection 配对，tree target 用子树根 key 配对，配对后的路径不再算 untracked；原有按内容配普通文件的规则保留。新增 4 条单测（工作区移动、staging 移动、tree target 移动、文件移动保留）。align 的 `--rename`/`--break` 用 `rename_in` 的配对结果写或撤 staging 移动；`--restore-delete` 和 `--restore-move` 只恢复被命名的 entry，`--restore` 自动选择；`write_tree_entry` 与 `restore_tree` 增加 entry 分支，file target 写 projection 内容，tree target 写 pinned 子树，嵌套 entry 由 `record_at` 定位后经 `write_entry_work` 写回。单测覆盖 rename、break、restore-move、restore-delete、tree target 的 modify 和整树恢复、嵌套 pinned tree 的读取与恢复；`tree_align` 覆盖 rename、break 和 undo。原有 `tests/tree` 的 `file_restore` 改为断言普通文件被拒并保留工作区内容。E2E 后：`--restore-delete`/`--restore` 可恢复已暂存删除的 entry（直接 entry 清 staging，嵌套恢复工作并留 V）；直接 entry 的 `--restore-staged` 从 Workspace store 兜底；clean `--restore-modify` 返回 `NotModified`；`--restore --completely` 传给已配对移动；tree 文件结果用 Layout 相对路径。嵌套 `--rename`/`--break` 仍未支持，见下节。

### S21. align 的文案、测试和导出

- **Files**: `app/cli/rola/src/cmd_align.rs`, `app/cli/rola/i18n/cmd_align.yml`, `tests/cli`, `dev/CHANGELOG-DETAILS.md`
- **Change**: 更新 `rola align` 的 help 和错误文案，说明 align 只处理树内 entry，普通文件请用 `tree add`、`track` 或 `fs-ops`；补用户审计场景、普通文件拒绝、journal/undo 和跨树移动的测试；changelog 记这一轮。
- **Verify**: `cargo ci i18n`，`cargo ci integration-test`，`cargo changelog`
- **Status**: done 2026-12-15。`cmd_align.yml` 加 `err_not_entry` 与 `err_not_entry_help`（按计划逐字），help 标题、说明、flag 文案和既有错误文案改为覆盖树内 entry 和 Layout entry，普通文件指向 `tree add`、`track`、`fs-ops`；`cmd_align.rs` 文档同步，`rola align -h` 在 `tests/cli` 里核对。`tests/cli` 新增 `tree_align` 场景，覆盖 help、普通文件拒绝（退出码 221）、`--restore-delete`、`--delete`、`--rename`、`--break`、`--move`、undo、Layout 到树、树到树和 UUID 冲突；E2E 补强后全套 `tests/cli` 1044 项（结果见 `## E2E 自测`），`tests/tree` 套件 315 项全过。`book/vcs-knowledge/tree.md` 增加 `## Aligning positions`，`dev/CHANGELOG-DETAILS.md` 加 3 条 feature entry（align、tree status rename、journal `tree_staged`），并修订 Feature 7 的根树句子、Feature 34 的 staging 句子和两个新 entry 的措辞；`CHANGELOG.md` 由 `cargo changelog` 重生成。E2E 后 `rola -h`、`status <entry>` 的 owner、workspace status 的 `old_path`、`status.entry*` 三条 i18n 键也补齐；`i18n`（2729 键）、`librorolala` 464、`rorolala-tree` 91；最终 `integration-test` 的 `it-cli` 1044、`it-tree` 315、.NET 825 项全过，其余闸门见下节。

## E2E 自测（2026-12-15）

- 方法：在 `.cache/e2e/` 下用 `build/bin/rola.exe` 和 `build/lib` 跑真实命令，隔离 `HOME`、`ROLA_DATA_HOME`、`ROLA_HOME`；主代理跑扫描、状态、staging、journal、忽略规则和嵌套场景，三个子代理并行跑 align 模式矩阵、组合与本地 Vault、C ABI 和文案/文档核对。完整报告见 `.cache/e2e/REPORT.md`，原始证据见 `align/FINDINGS.md`、`combos/FINDINGS.md`、`abi/FINDINGS.md` 与各场景目录。
- 修复（提交 `1a8c45d7`）：`modules/tree` 新增 `Positions`/`pinned_positions` 和 `scan_positions`，全部扫描调用方改传记录或暂存的完整位置（含嵌套），`tree add` 用 `write_staged` 清空等值暂存；刷新把被修改的外层 tree target 当作对嵌套位置的阻断；fs-ops 在改动前拒绝嵌套 `mv`/`cp` 目标；`tree rm` 对树目标要求 `--recursive` 并递归删除；align 先检查工作再改 staging，支持恢复已暂存删除、忽略规则、直接 entry 的 `--restore-staged` 读 Workspace store 兜底、clean `--restore-modify` 返回 `NotModified`、`--restore --completely` 传给已配对移动、文件结果用 Layout 相对路径、源工作仍在时拒绝 `--move`；journal 捕获路径下的文件效果；status 修正 entry owner、workspace status 的 `old_path` 与 `status.entry*` 文案；根 `rola -h` 与两处新的 changelog 措辞同步。
- 复核：`e2e-align` 的 F1、F4、F5、F6、F14、F16、F17、F18、根帮助 B9 通过，F8 的嵌套读取通过；`e2e-combos` 的 B1 到 B5 通过（嵌套刷新报告双 `Blocked`，内容保留；fs-ops 嵌套操作无文件、无 staging、无 journal 变化；`tree add` 到嵌套子路径改为正常的 94 路径错误）；`e2e-abi-docs` 的 B1 到 B6、B8、B9 通过，刷新后的 `build/lib` 上 C ABI 的 `ffi-tree` 与自定义 `abi_check` 通过（ABI 头/运行时均为 10300），重新生成的头文件和绑定零差异；zh 的 entry 行、target 标签、根帮助与拒绝文案通过检查。配对移动的 `--restore --completely` 在重新导出后实测返回 `restored_completely`。
- 最终闸门（在最终代码上）：`librorolala` 464、`rorolala-tree` 91、`tests/tree` 315、`tests/cli` 1044，`fmt-check`、`i18n`（2729 键）、`clippy`、`doc`、`generated`、`dotnet-lint`、`dotnet-check`、`integration-test` 全部退出 0（`integration-test` 里 `it-cli` 1044、`it-tree` 315、.NET 集成 825 项）；`cargo dev export` 全量导出通过，`build/lib` 的 C ABI `ffi-tree` 与自定义 `abi_check` 在刷新后通过。
### 已知限制（待人工 review 或决策，不阻塞本轮）

1. 嵌套位置的 `--rename`/`--break` 仍读不出移动，`--move` 可用；含嵌套位置的 tree target 移动同样不被外层 reading 配对。
2. fs-ops 嵌套 `mv` 仍不支持，已改为安全拒绝；`cp` 从嵌套位置到 Layout 或外层顶仍可用。移动嵌套位置请用 `align --move`。
3. undo 限制：文件被覆盖前的内容不在 store 时 undo 报 249，会报错而不再误回退上一个操作；`--restore-move` 的 undo 不把移动文件搬回；树目标移动的 `.rola-tree` 标记或空目录不被 undo 还原。
4. `--restore --completely` 仍有缺口：移动且编辑过的 entry 不按 move 配对；tree target 内多余文件不会被清掉。
5. 树内 symlink 被 `track` 后立即显示 modified；`--restore-modify` 会把 symlink 换成普通文件。
6. ABI 版本保持 `10300`，仓库政策要求 minor bump，等你决定；Windows import lib 直接链接 `ROLA_ABI_VERSION` 的既有问题仍在，`GetProcAddress` 可读。
7. 旧漂移：`opslog --json` 输出 null，部分 `status` JSON `update` 形状或 `refresh_entries.blocked` 中文等与计划 User-facing 表不完全一致；`tree status` 或 `rola status` 对 recorded ignored entry 仍显示 deleted，带 `--include-ignored` 才 clean。

详细复现见 `.cache/e2e/REPORT.md`。

## 视觉调整（2026-12-15，提交 `374d1f6d`）

- 用户反馈 `rola status` 和 `rola tree status` 的绘制过长、过丑，要求按 `todo/archived/plan-cli-visual/README.md` 的视觉指南统一观感，并用 `rola renderer-probe` 检查。`status`、`tree status`、`tree diff-stat` 仍保持阅读块和原有标记，不改成表格。
- 工作区 `rola status` 的默认绘制不再列树内的位置行，也不再输出 `header_entries` 块；每棵树仍以内容行计数，原有提示不变。`--json`、`--json-pretty`、`--format` 的结构化 reading 不变，仍带 `kind: "entry"`、`uuid`、`version`、`target_kind`、`old_path` 和 `update`。树内 `rola status` 与 `rola tree status` 继续显示详情。
- `tree status` 和树内 `status` 的位置行改为短身份：`entry <uuid8>@<version7> <target>`，UUID 用 Identity 角色，版本用 Revision 角色且不写 `blake3:` 前缀，target 用本地化的 `file`/`tree` 并着 Muted。版本更新写 `<uuid>@<old> -> <new>`，UUID 更新写 `<old> -> <new>@<version>`，新位置只写新的 `<uuid>@<version>`；完整值留在结构化输出。`tree diff-stat` 用同样的短身份。
- `renderer-probe status-tree 1/2` 的虚拟数据现在包含 file/tree target 的位置、版本更新、UUID 更新、新位置和位置 rename；`status-workspace 1` 仍携带 positions 数据而绘制不再显示它们。用 `--lang en`、`--lang zh-CN` 和 `--theme-choice text/simple/pretty` 检查了中英文与颜色。
- 测试：`cmd_status` 单测通过 renderer-probe 的树读取核对短头、箭头和完整值不出现；`tests/cli` 的 `tree_entries` 核对 `tree status` 短头、无 `blake3:`、工作区 `status` 不含位置详情、`tree diff-stat` 短头。`tests/cli` 1055 项（比 1a8c45d7 增 11 项），`tests/tree` 315 项，`cargo test -p rola` 117 项全过。
- 同步更新 `book/vcs-knowledge/tree.md`、`book/app/cli/output.md`（表格或阅读块都按短标识）与 `dev/CHANGELOG-DETAILS.md` 的 #17（标题与正文；同一个 Unreleased 版本的视觉调整，不新增 entry）以及 `CHANGELOG.md`。
- 最终闸门（工作区）：`fmt-check`、`i18n`（2721 键）、`clippy`、`doc`、`generated`、`integration-test`（`it-cli` 1055、`it-tree` 315、.NET 825）退出 0；`cargo test -p rola` 117 项通过（1 项既有 ignored）；`cargo dev export` 全量导出通过。
## Verification

这次改动触及 `modules/tree`、`modules/workspace-analyze`、`modules/status`、`librorolala`、`app/cli/rola` 的 `align`、`tree` 和 `sync`、i18n、C ABI、C# binding 以及 journal/undo。实现完成后按顺序跑：

1. `cargo ci fmt-check`
2. `cargo ci i18n`
3. `cargo ci test`
4. `cargo ci clippy`
5. `cargo ci doc`
6. `cargo ci generated`
7. `cargo ci integration-test`
8. `cargo ci dotnet-lint`
9. `cargo ci dotnet-check`
10. `cargo dev export-cli`
11. `cargo dev export-lib`
12. `cargo dev export-desktop`

每一轮只跑被触及的步骤，提交前跑全量。`cargo ci check` 的退出码是唯一判据。

## Out of scope

- 根级 `rola cp`、`rola mv`、`rola rm` 和 `--stage-in-tree`。这些由 `todo/plan-path-commands` 负责；本计划提供它们需要的解析和写回 API。
- 树内普通目录创建新的 tree entry。Q2 B 放到第二阶段。
- 树内普通文件的删除、移动和 rename。它们由 `tree add`、`track` 或 `fs-ops` 处理，align 只处理 entry。
- Desktop 的完整详情面板。本轮只保证 entry 作为叶子可见并可带标记。
- 旧树迁移。kind 4 是增量，旧树不需要迁移。
- 跨 Workspace 的同 UUID occurrence 检查。`hold`/`giveup` 只检查当前 Workspace。
- `git-rola` 的 `rola.toml` 和 `rola.lock`。
- 网络协议新增消息。树的传输沿用现有对象交换。
- 新的 `tree commit` 命令。

## User-facing text

下面的文案实现时逐字复制。`%{path}`、`%{uuid}` 这类占位符沿用现有 i18n 的写法。

| Key                                | en                                                                                                                            | zh-CN                                                                                               |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `tree.help` 行                     | `{refresh-entries} [TREE] "Refresh the entries a tree records"`                                                               | `{refresh-entries} [树] "刷新树内记录的条目"`                                                       |
| `tree.refresh_entries.description` | `Refresh the entries a tree records`                                                                                          | `刷新树内记录的条目`                                                                                |
| `tree.refresh_entries.complete`    | `Refresh the entries a tree records`                                                                                          | `刷新树内记录的条目`                                                                                |
| `sync.help` 行                     | `--skip-tree-entries "Do not refresh the entries a tree records"`                                                             | `--skip-tree-entries "不刷新树内记录的条目"`                                                        |
| `sync.complete.skip_tree_entries`  | `Skip the entries a tree records`                                                                                             | `跳过树内记录的条目`                                                                                |
| `fs_ops.cp.help` 行                | `--keep-uuid "Keep the entry UUID"`                                                                                           | `--keep-uuid "保留条目的 UUID"`                                                                     |
| `fs_ops.complete.keep_uuid`        | `Keep the entry UUID`                                                                                                         | `保留条目的 UUID`                                                                                   |
| `fs_ops.err_keep_uuid_outside`     | `--keep-uuid needs a tree on one side`                                                                                        | `--keep-uuid 需要有一侧在树内`                                                                      |
| `fs_ops.err_keep_uuid_help`        | `A copy between two paths of the Layout forks a new UUID, since a copied entry is another entry`                              | `布局中两个路径之间的复制会给副本新的 UUID，复制出来的条目是另一个条目`                              |
| `fs_ops.err_blocked_staged`        | `%{path} would stop being a tree over work its staging area still holds`                                                      | `%{path} 将不再是树，而它的暂存区仍有未提交的改动`                                                   |
| `fs_ops.err_blocked_holds`         | `%{path} holds entries, and a move of a directory of them into a tree is not recorded yet`                                    | `%{path} 下有条目，而把这样的目录移进树中暂不记录`                                                   |
| `fs_ops.err_blocked_uuid`          | `%{path} cannot keep the UUID it copies: this Layout already names it, and one entry has one path`                             | `%{path}` 不能保留被复制的 UUID：本布局已命名它，而一个条目只能有一个路径                            |
| `tree.refresh_entries.updated`     | `Updated %{path}`                                                                                                             | `已更新 %{path}`                                                                                    |
| `tree.refresh_entries.blocked`     | `Blocked %{path}: the work is modified`                                                                                       | `跳过 %{path}：工作区已修改`                                                                        |
| `tree.refresh_entries.unknown`     | `Unknown %{path}: no version to refresh from`                                                                                 | `无法刷新 %{path}：没有可用的版本`                                                                  |
| `align.err_not_entry`              | %{path} is a plain file inside a tree: `rola align` settles tree entries. Use `tree add`, `track` or `fs-ops` for plain files | %{path} 是树内普通文件：`rola align` 只处理树内 entry。普通文件请用 `tree add`、`track` 或 `fs-ops` |
| `align.err_not_entry_help`         | `A tree entry has its own uuid and version; a plain file does not`                                                            | `树内 entry 有自己的 uuid 和 version；普通文件没有`                                                 |
| `status.entry`                     | `entry`                                                                                                                       | `条目`                                                                                              |
| `status.entry_target_file`         | `file`                                                                                                                        | `文件`                                                                                              |
| `status.entry_target_tree`         | `tree`                                                                                                                        | `树`                                                                                                |

`tree ls-tree` 的 entry 行固定为 `160000 entry <uuid>@<version>\t<path>`，symlink 保持 `120000 link <target>\t<path>`。JSON 的 entry 用 `kind: "entry"`，加 `uuid`、`version`、`target_kind`，变化带 `update`。

`rola tree status` 和树内 `rola status` 的位置行按 `entry <uuid8>@<version7> <target>` 绘制：UUID 用 Identity 角色的 8 位头，版本用 Revision 角色的 7 位头，target 用 `entry_target_file` 或 `entry_target_tree` 的本地化词；版本更新写 `<uuid>@<old> -> <new>`，UUID 更新写 `<old> -> <new>@<version>`，新位置只写 `<uuid>@<version>`。工作区 `rola status` 的人类绘制不列位置详情，只在树的内容行计数；结构化输出仍逐条给出位置。`rola tree diff-stat` 用同样的短身份，不带 target。

## Revisions

| Date       | Base     | What changed                                                                                                                                                                                                                         |
| ---------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2026-12-11 | ea95549  | 第一版草稿。从 `todo/draft-entries-in-tree/README.md` 和用户补充的版本语义、hold/giveup、status 要求写出。                                                                                                                           |
| 2026-12-11 | ea95549  | Q1 到 Q11 全部定下。link 改名 entry；加入 U/V staging、refresh-entries、--skip-tree-entries、fs-ops cp/mv 双向和 --keep-uuid；清空开放问题。                                                                                         |
| 2026-12-11 | 1fa47175 | 加入 `## align 边界` 和 S18 到 S21；Q21 保持开放。                                                                                                                                                                                   |
| 2026-12-11 | 1fa47175 | 写入用户确认的 align 规则；Q21 定下：align 只处理 entry，普通文件不在范围。                                                                                                                                                          |
| 2026-12-11 | 1fa47175 | S3 中发现并用户确认：tree target 的 entry 记录另存 pinned 版本的 description key，否则有描述的树版本永远识别不出。                                                                                                                   |
| 2026-12-11 | 1fa47175 | S4：`write_back` 只写树直接持有的 entry；嵌套 position 以 `Precondition` 拒绝，等 S5／S11 的子版本写入。                                                                                                                             |
| 2026-12-11 | c3e91642 | S4 已提交（`5ed55908`）。S5 改成整块做：确定 `names_tree` 收窄、`Changed`/`prepare`/`commit` 的 entry 分支，新增 `rebuild_above` 子版本写入器；S5 标为 in progress，记录子块 1 已过。                                                |
| 2026-12-11 | c3e91642 | S5 完成。tree target 的 V 用例放在 `src/write/track.rs` 单元测试：CLI 尚无命令创建 tree target entry，`tests/cli` 只覆盖树内普通文件。                                                                                               |
| 2026-12-11 | 11e9aa11 | S6 完成。嵌套位置建子版本需要 creator 和 message：用当前账号，message 固定为 `retrack entry`。tree target 的工作区写回复用 `put_back`，嵌套 tree position 的写回仍等 S13。                                                           |
| 2026-12-11 | f078f759 | S7 完成。三条命令共用 `tweak::place_of` 与按位置的 `apply_with`；entry 的链操作只写 staging，`Effect::Entry` 仍只记 Layout，entry 的 undo 留到 S19。tree target 的写回用 `scan` 判脏后 `put_back`；布局外的树节点按需从 Vault 带入。 |
| 2026-12-13 | 32a2fed2 | S8 完成。`Wanted.inside` 记落点所在的树和树内路径；`resolve` 只读树的 staged 结构判定占位，`bring_in` 写工作区和 staging，Layout 不动；新增 `entry::write_back_projecting` 让记录用已经读到的 store key。CLI 用例缺席的原因记在 S8 的 Status 里。 |
| 2026-12-13 | 32a2fed2 | 复盘：`## Current state` 改名 `## Baseline`，写明它讲的是 S1 之前；新增 `### S5–S8 的落地现状`；S9 补 `**预备**`，记下要注入的两个资源和 `--keep-uuid` 的三条文案。 |
| 2026-12-13 | 8b0b8ad7 | S9 完成。`entry` 增加 `InsideTree`／`tree_of`／`place_at`／`remove`／`create`／`mark_tree`／`unmark_tree`／`Records`／`Places`／`places`；`cmd_fs_ops::read` 让 mv 和 cp 共用一次解析；`cp --keep-uuid` 与三条新拒绝（`Staged`、`Holds`、`Uuid`）；`tests/cli` 新增 `tree_moves` 33 项检查。文案表补四条。 |
| 2026-12-13 | 8b0b8ad7 | S10 完成。`TreePlan` 的 collapse 带 `MutableData`，新增 `staged` 指出有 staged 工作的子树；`init` 写 entry 而不是 file、用 `write_staged` 带 U 记录、结构写好后才去掉子树标记；`fold` 拆出折叠逻辑；子树有 staged 工作时拒绝（退出码 96）。 |
| 2026-12-13 | 7513fbc4 | S11 完成。新增 `refresh.rs`（`RefreshRequest` 走 `Common`，读 fetched copy 的版本，递归进 pinned 结构、从内向外写子版本）与 `tree refresh-entries` 命令；`pull_index` 改成 `pub(super)` 返回 `WriteError`；4 条单测 + 6 项 CLI 检查。 |
| 2026-12-13 | b601da9e | S12 完成。`sync --skip-tree-entries`；方向含 down 且非 dry-run 时 carry 与 journal 完成后对 Layout 里每棵树跑 `RefreshRequest`，结果并进 `refreshed`/`refresh_blocked`。CLI 侧只加帮助检查（无 Vault fixture）。 |
| 2026-12-14 | cc3279fa | S13 完成。`node_keys` 跟随 tree target 投影；`chain_store_keys` 互递归收 entry 的 version 链与 tree 投影；`Sources::bring_structure` 递归取内容；`write_worktree` 写 tree 投影；`remove_stale` 删投影命名的旧内容保留未跟踪工作；GC 把 pin 的 version 入 index 队列；existence 递归跟随投影。新 store 完整取回用库级单测验证（CLI 无 Vault fixture）。 |
| 2026-12-14 | da986efd | S14 完成。`Wanted` 按 `Uuid` 携带全部 occurrence（含嵌套）；expand 对树内命中返回 entry 的 `Uuid`、普通路径折叠成树，目录扫入树内 position；非 force 的 giveup 查每个 occurrence 的 version 与工作区干净（entry 用内容比 projection），hold 只查被命名的；force 越过 version/Changed 不越过 holder；`apply` 把新 owner 写进每个 occurrence 的 staging；`tree_changed` 对仅 owner 的 staged 变化放行。 |
| 2026-12-14 | fb3b8604 | S15 完成。`Change` 带 `record`（serde flatten，与 `TreeEntry` 同形）与 `update`（`EntryUpdate`，U/V 带前后值）；工作区 status 逐条流式输出树内 entry（Q8 A）；`status <entry 路径>` 经 `entry::locate` 答 owner 与版本链；`ls-tree` 的 `160000 entry <uuid>@<version>`；`TreeDiff.entries`；Desktop entry 叶子 + `· entry` 标记。 |
| 2026-12-15 | fb3b8604 | S16 完成。C ABI 补 entry 访问器与 C 用例，修好 `tests/ffi-c` 依赖并在本机实跑；ABI 版本保持 10300。提交 `9b3304c4` 并推 `origin`。 |
| 2026-12-15 | fb3b8604 | S17 完成。`tree.md` 与 12 条 S1 到 S4、S8 到 S16 的 changelog；align 的 changelog 留到 S21。提交 `9b3304c4` 并推 `origin`。 |
| 2026-12-15 | fb3b8604 | S18 到 S20 完成。align 按树内 entry 读路径，处理删除、跨树和跨 Layout 移动、rename/break/restore；树状态识别 position rename；journal 记 `tree_staged` 并可由 undo 还原。 |
| 2026-12-15 | fb3b8604 | S21 完成。align 文案与帮助、`tests/cli` 的 `tree_align`、`tests/tree` 的普通文件预期、`tree.md`、3 条新 changelog entry；全量集成套件与触及的闸门通过。 |
| 2026-12-15 | 9b3304c4 | S16 到 S21 提交并推 `origin`；`todo` 提交 `8bc2427`。 |
| 2026-12-15 | 9b3304c4 | E2E 自测：修扫描位置与嵌套状态、`tree add` 清暂存、刷新嵌套阻断、fs-ops 嵌套拒绝、`tree rm` 树目标递归、align 恢复顺序/已暂存删除/忽略规则/staged 存储/目录工作 journal/`--completely`/源工作仍在拒绝移动、status owner/`old_path`/`status.entry*`、根帮助与 changelog 措辞；记录剩余 undo/mark/嵌套 rename/fs-ops/symlink/ABI 限制，见 `## E2E 自测`。 |
| 2026-12-15 | 1a8c45d7 | 将 E2E 已知限制展开为单独小节（7 条），供人工 review 与决策。 |
| 2026-12-15 | 1a8c45d7 | 视觉调整，提交 `374d1f6d`：工作区 `status` 不再绘制树内位置详情；`tree status`/树内 `status`/`tree diff-stat` 用 8 位 UUID 头、7 位版本头、角色色和旧到新的箭头；渲染探针与测试补强；`tree.md`、`output.md` 与 changelog #17 更新。 |

## Resolved questions

- Q1：版本命令只写树的 staging，树 version 由树根的 `track` 提交。
- Q2：`track` 更新已有 entry，并把树内普通文件签成新 entry；树内普通目录创建新 entry 放到第二阶段。
- Q3：本轮支持 `track` 进入 tree target，创建子版本并更新父 entry；staging 记录 U/V，按 Q9 A 存放。
- Q4：新增 `rola tree refresh-entries`，`sync --down-only` 调同一趟，`--skip-tree-entries` 关闭。
- Q5：非 force 的 `giveup` 检查同一 `Uuid` 在本地 Layout 和所有树内 entry 的每个 occurrence，任何一个修改就拒绝；`hold` 只检查被命名 occurrence 的 version。
- Q6：类型定名 `entry`；`ls-tree` 用 `160000 entry <uuid>@<version>`，symlink 输出保持不变。
- Q7：`tree init` 折叠和 `fs-ops mv`、`fs-ops cp` 双向都做。`mv` 始终保持 uuid；`cp` 默认新 uuid，`--keep-uuid` 保持源 uuid，树外到树外报错。
- Q8：本轮定 JSON：`kind: "entry"`，加 `uuid`、`version`、`target_kind`。
- Q9：staging 保留完整 structure，旁边加 `.rola-tree/staging/entries` 记录 U/V；缺失时退回结构差异。
- Q10：`--force` 是用户的显式覆盖，越过 version 和 `Changed`，永不越过 holder。
- Q11：只有 `cp` 接受 `--keep-uuid`；`mv` 本就保持 uuid；`cp --keep-uuid` 在树外到树外报错。
- S5 整块做，不拆成半截：子块 1 抽「子版本写入器」`rebuild_above` 并单测，子块 2 改 `names_tree` 收窄加 `prepare` 的 entry 分支（含 `place_of`），子块 3 让 `commit` 接 `write_back` 并补 `tests/cli` 两条用例。用户已确认这三步顺序。
- 刷新递归进入 tree target，用 visited set 和深度上限防环；从内向外创建子版本，creator 用当前账号，message 固定为 `refresh entries`。
- 所有权以 Vault 的 Layout 为准，entry 的 owner 是缓存；`hold`/`giveup` 成功后回写 occurrence。
- 节点格式保留 `RLTN` v1，新增 kind 4。旧构建拒绝含 entry 的树，旧树仍可读。
- 不新增 `tree commit`，树 version 由 `track` 在树根提交。
- align 只处理 entry。普通文件的删除、移动和 rename 不在 align 的范围内，由 `tree add`、`track` 或 `fs-ops` 处理，`tree status` 把普通文件的移动视作删除和新建。
- align 的树内移动是 entry move，不是删除加创建。
- align 的树间移动是源树删除、目标树新增，两棵树的 staging 各写一条。
- align 的树内 entry 到树外是内部删除、外部新增 Layout 条目，保留同一个 uuid 和 version；外部已有同 uuid 的 Layout 条目时 align 失败。反向是外部删除 Layout 条目、内部新增 entry。
- align 的删除只写 staging，树的 version 由 `track` 提交；`--rename` 和 `--break` 用树的 `TreeStatus`；`--restore-delete` 和 `--restore-move` 只作用于单个 entry；树 staging 写 `TreeStaged`；树到树移动本轮支持；不自动提交树 version。

## Open questions
