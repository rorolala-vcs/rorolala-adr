---
base-commit: ea95549
date: 2026-12-11
work-on: wip/entries-in-tree
---

# 树内条目（link）

> 状态：草稿。Q1 到 Q8 未定，`## Open questions` 清空之前不要运行 `work`。
>
> 关系：`todo/plan-path-commands` 的 Q19 阻塞在树的形态上。本计划定下 link 的数据模型和命令语义后，要回头更新那份计划的 Q19 和跨形态 `mv` 的边界。
>
> 位置：`todo/` 是独立的 ROLA ADR 仓库（`todo/.git`，远端 `rorolala-adr`），本计划在该仓库提交；外层 `rorolala-vcs` 仓库忽略 `todo/`。

## Goal

让树版本能记录树内条目：一个路径指向某个 `Uuid` 的一个 version，并携带完整的 entry 记录与投影 key。树内条目不进入 Layout 的 entries，但享有完整的版本语义，包括 `track`、`retrack`、`tweak`、`cut`、`collapse`、`status`、`hold`/`giveup` 和 `sync` 刷新。任务完成后，树内条目和 Layout 条目在版本命令、所有权和状态读取上只差记录位置。

## Current state

### 树版本现在能记录什么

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
- `rola fs-ops mv` 用 `touched`/`inside` 把路径读成 Layout path（`app/cli/rola/src/cmd_fs_ops.rs:438`、`:464`），`plan_mv` 在 `mv.rs:436`。树内路径不会产生 Link。

### 所有权和状态现在怎样看树

- `rola hold`/`giveup` 的 `expand` 把树内任何路径折叠成树本身：`src/write/ownership.rs:324` 的 `expand`，`:380` 的 `tree_under`。
- `settled` 在 `src/write/ownership.rs:1143` 检查 version 和 `Changed`，`tree_changed` 在 `:1172`。
- `src/write/ownership.rs:295` 到 `:301` 在 `--force` 时跳过整个 `settled`。这意味着 `rola giveup --force` 今天可以带走已修改的工作。这个计划要修掉它：`--force` 只越过 version，永不越过 `Changed`。
- 树状态由 `modules/tree/src/status.rs:123` 的 `compare` 比较 recorded、staged 和 work，`:189` 的 `compare_nodes` 按节点 key 走。
- C ABI 把树 kind 暴露成字符串：`src/lib.rs:314` 的 `TreeEntry::kind`，只有 `file`、`directory`、`symlink`。
- Desktop 读 `TreeChange.Kind` 字符串来画树行（`app/desktop/Plugins/RorolalaVCSPlugin/TreePanel.cs:1314`），没有单独的 tree entry kind 枚举。

### 传输和回收现在怎样看树

- `src/write/sync.rs:746` 的 `chain_store_keys` 收集版本链和树节点，`:775` 用 `structure.content_keys()` 收集内容。
- `src/write/sync_apply.rs:871` 的 `receive_tree` 把结构写回工作区，`:911` 的 `remove_stale` 删除旧结构命名的路径。
- `src/gc.rs:305` 的 `expand` 按节点走，`:341` 处理每个节点条目。
- `modules/status/src/existence.rs:192` 用 `read_structure` 判断树的内容是否齐全。

## Data model

### Link 记录

一个 link 是树结构里的一个位置，它固定一个 `Uuid` 的一个 version，并把该 version 的内容投影成文件或目录。它同时携带完整的 entry 记录，因为树内条目没有自己的 Layout entry：

```rust
pub struct LinkEntry {
    /// The entry identity this position follows.
    id: Uuid,
    /// The entry record this position pins: kind, owner, version, description, preference.
    data: MutableData,
    /// The content the version projects to: a file's storage key, or a tree's root node key.
    projection: Key,
}
```

`data.kind()` 决定 link 投影成 file 还是 tree。`data.version()` 不能是 `[0; 32]`，因为根版本没有内容。`projection` 也不能是 `[0; 32]`。`MutableData::new` 从 Layout 类型重建，`with_kind` 决定 file 或 tree。

`TreeEntry` 增加 `link: Option<LinkEntry>`，并增加 `TreeEntry::link(path, link)` 和 `TreeEntry::link()`。`EntryKind` 增加 `Link = 4`。link 在父结构里是一个叶子，不能有子路径。

### Node 字节

保留 `RLTN` v1 和现有三种条目的编码，只增加 kind 4。旧构建读到 kind 4 会以 `TreeError::Malformed` 拒绝，读旧树不受影响。版本号不升，因为 frame 和字段布局没变，只是 kind 集合扩大。

```text
entry: kind u8 | name u32+utf8
  link: target kind u8 | flags u8 | uuid 16 | version 32 | projection key 32
        | owner text (when flags bit 0) | description text | preference text (when flags bit 1)
```

- `target kind` 用 Layout 的 `EntryKind::id()`：`0` 是 file，`1` 是 tree。
- `flags` 的 bit 0 表示 owner 存在，bit 1 表示 preference 存在。其余 bit 必须为 0。
- 所有 text 是 `u32` 长度加 UTF-8，和现有 `put_text`/`take_text` 一致。
- 解码时拒绝未知 `target kind`、未知 flag、根版本、零 projection，以及不是 canonical 的字节。

### Canonical 规则

- link 的 `name` 和 file 一样，是一个路径组件，normalize 后按名字排序，不能重复。
- link 不能是父路径。`TreeStructure::build` 的父检查把非 `Directory` 都当叶子，link 自然适用。
- 同一个 `Uuid` 可以在同一棵树里出现多次；同一个路径只出现一次。每次出现是独立的 pin。
- 同一个 `Uuid` 的不同 link 可以 pin 不同 version，拥有不同的 owner、description 和 preference。刷新是逐个 link 的。
- 树的 version 由节点字节决定，因此 link 的 `id`、`data` 或 `projection` 任何变化都会产生新的树版本。

同一个 `Uuid` 可以同时出现在 Layout 条目和若干 link 里。Layout 条目是这个 Workspace 的本地 head，link 是位置上的 pin。刷新时先读本地 Layout 条目，没有则读 Vault 缓存副本；`giveup` 则检查所有位置，见 S14。`track` 更新一个 link 时，owner 取 creator，description 置空，preference 沿用 link 自己的；刷新更新 link 时，owner 取 upstream，description 和 preference 保持 link 自己的。这和现有 `track` 与 `sync` 对 Layout 条目的写法一致。`tree add` 命中被修改的 link 时把它当普通文件暂存，相当于显式脱开 link；更新 link 的版本走 `track`。只有本地独有、Vault 也不认识的 `Uuid` 没有 head，刷新报告 unknown；它仍然可以被 `track` 沿自己的 pin 前进。

所有权以 Vault 的 Layout 为准，link 的 owner 是 pin 或刷新时的缓存。`hold`/`giveup` 成功后，对每个 occurrence 把新 owner 写进树的 staging，树的版本仍由用户提交；不写入树时，link 的 owner 在下次刷新时更新。状态读取时，本地 Layout 有同一 `Uuid` 的条目就以它为准，没有则以 link 的 `data` 为准。

### 投影和 scan

link 的 `projection` 让树结构保持自包含。读取和写出内容不需要 VCS index：

- file link：`projection` 是文件内容 key，和普通 file 的 `storage` 同义。`content_keys` 收集它。
- tree link：`projection` 是子结构根节点的 key，和 tree version 的 `storage_hash` 同义。节点遍历跟随它，`content_keys` 不把它当内容 key。

`scan` 需要知道哪些路径是 link，才能把工作区内容读回结构：

- file link：读取文件，摘要等于 `projection` 时产出 LinkEntry，否则产出普通 file 条目。后者让状态显示为 link 被修改，`track` 可以据此创建新版本，`tree add` 可以显式脱开 link 变成普通文件。
- tree link：把目录按子树扫描并构造节点，根 key 等于 `projection` 时产出 LinkEntry，否则产出子树条目。状态只在 link 路径报告修改，`track` 可以据此创建子版本，第一阶段的嵌套编辑范围见 Q3。

`compare` 对 Link 与 File、Link 与 Directory 的特殊情况报告 `Modified`，kind 仍是 `Link`，避免把“link 内容变了”说成“类型变了”。

### 记录位置和写回

新增一个路径解析层，供所有版本命令使用：

```rust
pub enum Position {
    Layout(LayoutPath),
    Link { tree: Tree, path: String },
}

pub struct Located {
    pub id: Uuid,
    pub data: MutableData,
    pub position: Position,
}
```

`locate` 先按 `local_path` 得到 Layout path，命中 `layout.id_of` 时返回 Layout。否则找最近的树，读 staged 结构（没有则读 recorded 结构），如果相对路径是 link 就返回 Link。其余路径不是 entry。

`write_back` 对 Layout 用 `layout.batch().update_entry`，对 Link 读树的 staged 结构（没有则读 recorded），替换 link 的 `data` 和 `projection`，写回 staging。写回前用 `Staging::lock` 保护，树的版本仍由对树根的 `track` 提交。

## Decisions

| Decision     | Value                                                      | Why                                                                   |
| ------------ | ---------------------------------------------------------- | --------------------------------------------------------------------- |
| 名字         | `link`，待 Q6 确认                                         | 用户草案的首选；需要先解决 `ls-tree` 里 symlink 的输出词冲突          |
| 记录位置     | 树的 node 和 structure，不写 Layout entries                | 用户要求树内引用不进入 Layout                                         |
| link 数据    | `Uuid` 加完整 `MutableData` 加 `projection`                | 完整版本语义需要 owner、description、preference；投影需要 content key |
| 节点 kind    | `Link = 4`，`RLTN` 保持 v1                                 | frame 未变；旧构建拒绝 kind 4，旧树仍可读                             |
| 版本约束     | link 的 version 不能是根版本，projection 不能是零 key      | 根版本没有内容，零 key 不是合法内容 key                               |
| 树的内容变化 | link 的任何字段变化都改变节点和树 version                  | 用户要求 uuid 和 version 的变化记作树内容变化                         |
| 重复 link    | 同一 `Uuid` 可在同一棵树里出现多次，各自 pin               | 用户要求同一版本可多次签入                                            |
| 刷新来源     | 先本地 Layout，再 Vault 的缓存副本                         | 本地条目优先，远端条目用已取回的副本                                  |
| 刷新深度     | 每次只刷新树里直接记录的 link，不递归进入 tree link        | 避免 UUID 跟踪循环和级联提交                                          |
| `sync` 集成  | `--down-only` 方向默认刷新，`--no-update-tree-link` 关闭   | 用户草案指定                                                          |
| `--force`    | 只越过 version，永不越过 `Changed`                         | 用户要求不带走已修改的工作                                            |
| 命令写回     | 版本命令写树的 staging；树的 version 由 `track` 在树根提交 | 推荐值，待 Q1 确认                                                    |
| 提交命令     | 不新增 `tree commit`，`track` 仍是唯一提交入口             | 现有模型                                                              |
| 退出码       | 复用 `EC_ERR_TREE_FAILED` 和 `EC_ERR_SYNC`                 | 第一阶段没有需要新字节的可分支失败                                    |
| 循环         | version 引用天生无环；拒绝 link 指向自己或祖先树的 `Uuid`  | 防止刷新自指和无限增长                                                |
| 生成文件     | C 头文件和 C# binding 只由 `cargo dev export-lib` 生成     | 项目规则禁止手改生成文件                                              |

## Steps

### S1. 增加 LinkEntry 和 EntryKind::Link

- **Files**: `modules/tree/src/structure.rs:16`, `:78`, `:202`, `:272`, `:390`, `modules/tree/src/lib.rs:31`
- **Change**: `EntryKind` 增加 `Link = 4`。`TreeEntry` 增加 `link: Option<LinkEntry>` 和 `TreeEntry::link`、`link()`。`LinkEntry.data` 是 `rorolala_layout::MutableData`，`data.kind()` 是 file 或 tree，代码里用 alias 区分 `rorolala_layout::EntryKind` 和 `rorolala_tree::EntryKind`。`TreeStructure::build` 和 `validate_entry` 接受 link，按 file 的父规则处理。`content_keys` 加入 file link 的 `projection`；tree link 的根 key 是节点 key，由 node 遍历跟随。serde 形状增加 link 字段。补 round-trip、父冲突和 content_keys 测试。
- **Verify**: `cargo ci test -p rorolala-tree`
- **Status**: pending

### S2. 编解码 link 节点

- **Files**: `modules/tree/src/node.rs:38`, `:60`, `:111`, `:156`, `:390`, `:537`, `:775`, `:843`, `:877`, `:941`, `:966`, `book/vcs-knowledge/tree.md:30`
- **Change**: `NodeEntryKind` 增加 `Link { id, data, projection }`。`entry_kind`、`mode`、`storage`、`node`、`target`、`flat` 增加 link 分支。`put_entry`/`take_entry` 写入和读取上面的字节形状。`decode` 拒绝根版本、零 projection、未知 target kind 和未知 flag。`push_entries`、`Built`、`insert_built`、`build_node` 支持 link。保留 `VERSION = 1`。更新 book 的字节说明。
- **Verify**: `cargo ci test -p rorolala-tree`，`cargo ci doc`
- **Status**: pending

### S3. 让 scan、status 和 merge 认识 link

- **Files**: `modules/tree/src/scan.rs:48`, `modules/tree/src/tree.rs:325`, `modules/tree/src/status.rs:123`, `:189`, `modules/tree/src/merge.rs:26`, `src/write/track.rs:2416`, `src/write/ownership.rs:1208`
- **Change**: `scan` 增加 link map 参数（或 `&TreeStructure`），file link 用 `projection` 验证，tree link 用子结构根 key 验证。`compare_nodes` 在通用的 kind 不匹配分支之前处理 Link 与 File、Link 与 Directory，报告为 `Modified` 且 kind 为 `Link`。`merge` 按 `TreeEntry` 相等处理 link，补测试。更新所有 `Tree::scan` 调用点。本步只做状态和读取，不做嵌套编辑。
- **Verify**: `cargo ci test -p rorolala-tree`，`cargo ci test -p librorolala`
- **Status**: pending

### S4. 增加路径到 entry 的解析和写回

- **Files**: 新增 `src/write/entry.rs`、`src/write/mod.rs`、`modules/tree/src/staging.rs:91`、`:164`
- **Change**: 增加 `Position`、`Located`、`locate`、`write_back`、`projection_of`。`locate` 先查 Layout，再查最近的树和 staged 结构里的 link。路径落在 tree link 内部时按 Q3 处理：第一阶段返回该 tree link 或拒绝继续，第二阶段递归进入子结构，用 visited set 防环。`write_back` 对 Layout 更新 Layout，对 Link 在 `Staging::lock` 保护下替换 staged 结构里的 link 并写回 staging。`projection_of` 从 version 经 variant 的 `storage_hash` 得到投影 key。增加 link occurrence 遍历，供 S14 和 S15 使用。
- **Verify**: `cargo ci test -p librorolala`
- **Status**: pending

### S5. 让 track 作用于 link 和树内普通文件

- **Files**: `app/cli/rola/src/cmd_track.rs`, `src/write/track.rs:2335`, `:1998`, `src/write/entry.rs`
- **Change**: 路径解析到 Link 时，以 link 的 version 为 base 创建新 version，更新 link 的 `data` 和 `projection`，写回树的 staging。路径是树内普通文件时，创建新 `Uuid`、version 和 link，写回 staging。树根仍走 `commit_tree`。是否把普通文件自动签成 link 由 Q2 决定。link 的 version 不在本地 index 时按现有 index 失败拒绝，不创建孤立版本。
- **Verify**: `cargo ci test -p librorolala`，集成用例：在树里 `track` 一个文件后 `tree ls-tree` 出现 link，`tree status` 出现 staged link
- **Status**: pending

### S6. 让 retrack 作用于 link

- **Files**: `app/cli/rola/src/cmd_retrack.rs`, `src/write/retrack.rs:1846`, `:1790`, `:2483`, `src/write/entry.rs`
- **Change**: `locate` 返回 Link 时，`retrack` 的目标 version 或目标 entry 写进 link 的 `data` 和 `projection`，写回树的 staging，不写 Layout。普通树内路径仍走 `tree_above`。`--only-index`、`--deny-jump`、`--fork` 的语义按 link 的 version 生效。
- **Verify**: `cargo ci test -p librorolala`，集成用例
- **Status**: pending

### S7. 让 tweak、cut、collapse 作用于 link

- **Files**: `app/cli/rola/src/cmd_tweak.rs:333`, `cmd_cut.rs:218`, `cmd_collapse.rs:218`, `src/write/tweak.rs:2297`, `:2417`, `src/write/cut.rs:297`, `src/write/collapse.rs:331`
- **Change**: 把 `tree_above(...).unwrap_or(path)` 换成 `locate`。三条命令的链操作以 link 的 version 和 `data` 为起点，结果写回 link 的 `data` 和 `projection`，再写回树的 staging。普通树内路径保持现状。link 的 upstream 条目按 `Uuid` 从本地 Layout 或 Vault 缓存副本里读，不能按路径读。
- **Verify**: `cargo ci test -p librorolala`，三个集成用例
- **Status**: pending

### S8. 让 bring 把条目带进树

- **Files**: `src/write/bring.rs:70`, `:1488`, `:2038`, `:2269`, `app/cli/rola/src/cmd_bring.rs`, `src/write/entry.rs`
- **Change**: 目的地落在树内时，landing 相对树根解析，检查树的 staged 结构和工作区，生成 `LinkEntry` 并写 staging。`LinkEntry` 的 `id` 和 `data` 取远端条目，`projection` 取 `bring_in` 已经读到的 store key。内容写进工作区，Layout 不新增条目。目标 `Uuid` 等于所在树或祖先树的 `Uuid` 时拒绝。`BringMode::RootTree` 不变。
- **Verify**: 集成用例：`rola bring <entry> <tree-path>` 后 `tree ls-tree` 出现 link，`rola layout entries` 不变
- **Status**: pending

### S9. 让 fs-ops mv 把路径移入树

- **Files**: `app/cli/rola/src/cmd_fs_ops/mv.rs:436`, `app/cli/rola/src/cmd_fs_ops.rs:438`, `:464`, `src/write/entry.rs`, `src/write/tree_init.rs:176`
- **Change**: Layout 条目移入树时，删除 Layout 条目，在目标树的 staging 里生成 link。源是树条目时，确认它没有 staged 工作，去掉 `.rola-tree` 标记和 staging，生成 tree link。源是未跟踪文件时只移动字节。树内 link 在同一棵树内移动时更新 staging 路径。移出树的范围见 Q7。
- **Verify**: 集成用例：普通文件、树条目、未跟踪文件各一条
- **Status**: pending

### S10. 让 tree init 把 Layout 条目折叠成 link

- **Files**: `src/write/tree_init.rs:92`, `:176`, `app/cli/rola/src/tree/cmd_tree_init.rs`
- **Change**: 有 version 的条目生成 link，保留 `Uuid`、`MutableData` 和投影 key；没有 version 的条目保留为普通文件。子目录本身是树条目时，按 Q7 决定生成 tree link 还是保持现状。删除对应的 Layout 条目。
- **Verify**: 集成用例：`tree init --force` 后 `tree ls-tree` 是 link，`rola layout entries` 不再列出这些条目
- **Status**: pending

### S11. 增加刷新命令

- **Files**: 新增 `app/cli/rola/src/tree/cmd_tree_refresh_links.rs`、`app/cli/rola/src/tree.rs`、`src/write/refresh.rs`、`app/cli/rola/i18n/cmd_tree.yml`
- **Change**: 新增 `rola tree refresh-links`（名字见 Q4）。读目标树的 staged 或 recorded 结构，对每个直接 link 查本地 Layout 和 Vault 缓存副本里的 head version。不同则更新 link 的 `data` 和 `projection`，写回 staging，并把新内容写进工作区。不提交树 version。工作区被修改的 link 报告 blocked，不覆盖。命令带 help、description、completion、renderer、failure 和退出码。
- **Verify**: `cargo ci i18n`，集成用例：本地 head 前进后刷新，link version 更新且树出现 staged 变化
- **Status**: pending

### S12. 让 sync --down-only 刷新树内 link

- **Files**: `app/cli/rola/src/cmd_sync.rs:70`, `:105`, `:168`, `src/write/sync_apply.rs`, `src/write/refresh.rs`, `app/cli/rola/i18n/cmd_sync.yml`
- **Change**: 增加 `--no-update-tree-link`，加入 picker、help、completion 和 i18n。方向包含 down 时，在 Layout 交换之后对本地每棵有路径的树跑 S11 的刷新。`--dry-run` 只报告。`--no-update-tree-link` 跳过整趟。被修改的 link 按 `Blocked` 报告，不覆盖。
- **Verify**: `cargo ci i18n`，集成用例：`sync --down-only` 刷新，`--no-update-tree-link` 不刷新
- **Status**: pending

### S13. 让传输、GC 和存在性检查跟随 link

- **Files**: `src/write/sync.rs:746`, `:775`, `src/write/sync_apply.rs:695`, `:871`, `:911`, `src/fetch.rs:551`, `src/gc.rs:305`, `:341`, `modules/status/src/existence.rs:192`, `src/storage_read.rs`
- **Change**: `chain_store_keys` 递归收集 link 的 version 链、file 投影和 tree 投影的节点。`TreeReader::node_keys` 跟随 tree link 的 `projection`，用 seen 集合防重复。`bring_tree_inside` 为 link 请求内容。`receive_tree` 和 `write_worktree` 写 link 的投影，`remove_stale` 删除 link 命名的旧内容但保留未跟踪工作。GC 的 `expand` 对 file link 展开内容，对 tree link 展开节点，并把 link 的 version 加入 index 队列。
- **Verify**: `cargo ci test -p librorolala`，集成用例：带 tree link 的树在新 store 里可完整取回
- **Status**: pending

### S14. 让 hold 和 giveup 看到同 UUID 的所有出现

- **Files**: `src/write/ownership.rs:295`, `:324`, `:380`, `:1143`, `:1172`, `app/cli/rola/src/cmd_ownership.rs`
- **Change**: `Wanted` 携带 `Uuid` 和全部 occurrence（Layout 路径、file link、tree link）。occurrence 从树的 staged 结构读，没有 staged 结构时读 recorded。`expand` 命中 link 时返回 link 的 `Uuid`，树内普通文件仍折叠成树。嵌套 tree link 按 `projection` 递归读子结构，用 visited set 防环，深度受 `MAX_DEPTH` 限制。把 `settled` 拆成 version 闸门和 changed 闸门：`giveup` 对每个 occurrence 检查 version 和工作区干净，任何一个有修改就报 `Changed`；`--force` 只跳过 version，不跳过 `Changed`。`hold` 只检查被命名 occurrence 的 version。`apply` 成功后把新 owner 写进每个 occurrence 的 link staging，树的版本由用户提交。拒绝和报告带上 occurrence 路径。
- **Verify**: `cargo ci test -p librorolala`，集成用例：同一 UUID 在 Layout 和两棵树里，giveup 发现其中一处修改时拒绝
- **Status**: pending

### S15. 让 status 呈现 link

- **Files**: `modules/tree/src/status.rs:123`, `modules/workspace-analyze/src/tree_diff.rs`, `app/cli/rola/src/cmd_status.rs:1033`, `:1149`, `:1255`, `app/cli/rola/src/tree/cmd_tree_status.rs`, `cmd_tree_ls_tree.rs:64`, `:261`, `cmd_tree_diff_stat.rs`, `modules/rola-sharp/TreeScope.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/TreePanel.cs:1314`, `app/cli/rola/i18n/cmd_status.yml`, `cmd_tree.yml`
- **Change**: 工作区 `status` 逐条列出树内 link 的 staged 和 unstaged 变化，kind 为 `link`，带 `Uuid` 和 `version`。`status <link 路径>` 解析到 link 并显示该 entry 的 owner 和版本链。`tree ls-tree` 增加 link 一行（格式见 Q6）。`TreeDiff` 增加 link 变化。Desktop 把 link 当叶子显示并加 link 标记。JSON 形状见 Q8。
- **Verify**: `cargo ci i18n`，集成用例，`cargo ci dotnet-check`
- **Status**: pending

### S16. 扩展 C ABI 并重新生成绑定

- **Files**: `src/lib.rs:298`, `:306`, `:314`, `tests/ffi-c/` 的树用例、生成的 C 头文件和 `modules/rola-sharp/RorolalaBinding.cs`
- **Change**: `TreeEntry::kind` 返回 `link`。增加 `link_target`、`uuid`、`version`、`owner`、`description`、`preference` 访问器。只通过 `cargo dev export-lib` 生成头文件和 C# binding，不手改生成文件。补 C 用例的行为检查。
- **Verify**: `cargo ci integration-test`，`cargo dev export-lib`，`cargo ci generated`
- **Status**: pending

### S17. 更新文档和 changelog

- **Files**: `book/vcs-knowledge/tree.md`、`modules/tree/README.md`（边界变化时）、`dev/CHANGELOG-DETAILS.md`
- **Change**: 记录 kind 4、link 记录、投影、刷新和所有权规则。changelog 用 `cargo changelog` 写。
- **Verify**: `cargo ci generated`，`cargo changelog`
- **Status**: pending

## Verification

这次改动触及 `modules/tree`、`modules/workspace-analyze`、`modules/status`、`librorolala`、`app/cli/rola`、i18n、C ABI 和 C# binding。实现完成后按顺序跑：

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
- 移出树的完整语义。Q7 决定是否本轮做。
- 嵌套 tree link 的编辑和子版本提交。Q3 决定是否本轮做。
- Desktop 的完整详情面板。本轮只保证 link 作为叶子可见并可带标记。
- 旧树迁移。kind 4 是增量，旧树不需要迁移。
- 跨 Workspace 的同 UUID occurrence 检查。`hold`/`giveup` 只检查当前 Workspace。
- `git-rola` 的 `rola.toml` 和 `rola.lock`。
- 网络协议新增消息。树的传输沿用现有对象交换。
- 新的 `tree commit` 命令。

## User-facing text

Q4、Q6、Q8 定下后再写最终中英文文案。本计划只固定用户已经给出的 `--no-update-tree-link` 这个名字。它的 help、completion 和错误文案要等 Q6 决定 `link` 是否保留后一起写，避免同一概念出现两个词。

## Revisions

| Date       | Base    | What changed                                                                                                       |
| ---------- | ------- | ------------------------------------------------------------------------------------------------------------------ |
| 2026-12-11 | ea95549 | 第一版草稿。从已删除的 `draft-entries-in-tree` 和用户补充的版本语义、hold/giveup、status 要求写出。保留 Q1 到 Q8。 |

## Resolved questions

- link 必须携带完整的 entry 记录和投影 key。只存 `uuid + version` 无法支撑 `track`、`retrack`、`tweak`、`cut`、`collapse`。
- link 的 version 和 uuid 变化记作树内容变化，因此 link 字段进入节点字节和树 version。
- 同一 `Uuid` 可以在树里出现多次，每次出现是独立的 pin。
- `sync --down-only` 默认刷新树内 link，`--no-update-tree-link` 关闭。
- `hold`/`giveup` 必须看到同 UUID 在 Layout 和所有树里的出现。`giveup` 不能带走已修改未追踪文件。
- `--force` 不能跳过 `Changed`。当前 `src/write/ownership.rs:295` 的行为要修。
- `status` 必须在工作区级别和单路径级别呈现 link。
- 节点格式保留 `RLTN` v1，新增 kind 4。旧构建拒绝含 link 的树，旧树仍可读。
- 刷新每次只处理树里直接记录的 link，不递归进入 tree link，避免 UUID 循环和级联提交。
- 不新增 `tree commit`，树 version 由 `track` 在树根提交。

## Open questions

- **Q1 写回目标**：`track`、`retrack`、`tweak`、`cut`、`collapse` 作用于 link 时，写回树的 staging，还是自动提交树的 version？推荐写回 staging，树 version 由树根的 `track` 提交。自动提交需要 creator、message 和所有权策略，且会把用户的显式提交变成隐式。
- **Q2 track 范围**：`track` 只更新已有 link，还是把树内普通文件签成新 link（新 `Uuid` 加 version）？普通目录是否也创建 tree link？推荐普通文件签成 link，普通目录的嵌套 tree link 放第二阶段。全部本轮做会同时引入嵌套 staging 和子版本提交。
- **Q3 嵌套编辑**：tree link 内部的工作是否可编辑，`track` 是否创建子版本并更新父 link？推荐第一阶段只刷新和只读，第二阶段打开嵌套编辑。本轮做会放大 scan、status、staging 和提交的范围。
- **Q4 刷新命令**：刷新命令是否独立？名字是什么？推荐新增 `rola tree refresh-links`，`sync --down-only` 调同一趟。只放 sync 里会让离线刷新必须走 sync 的完整流程。
- **Q5 所有权规则**：`hold`/`giveup` 的 occurrence 规则是否按 Resolved 里的写法？推荐 `giveup` 检查所有 occurrence 的 version 和工作区，`hold` 只检查被命名 occurrence。更严格的 giveup 会在某处有旧 pin 时拒绝，但不会丢工作。
- **Q6 命名**：`link` 与 `tree ls-tree` 的 symlink 输出词 `120000 link <target>` 撞名。保留 `link` 还是换名？推荐保留 `link`，symlink 输出词改成 `symlink`，新类型打印 `160000 link <uuid>@<version>`。代价是现有 `ls-tree` 输出格式变化，依赖它的脚本要改。
- **Q7 折叠与移出**：`tree init` 折叠成 link，以及 `fs-ops mv` 移出树，本轮做还是后续？推荐 `tree init` 折叠做，移出树放后续。移出树要恢复 `.rola-tree`、baseline 和 staging，范围大。
- **Q8 status JSON**：`status --json` 的 link 字段形状是否本轮定？推荐本轮定：`kind: "link"`，加 `uuid`、`version`、`target_kind`。不改 JSON 会让 Desktop 和脚本拿不到 link 的身份。
