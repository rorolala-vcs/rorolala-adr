---
base-commit: cf2704c
date: 2026-12-18
work-on: wip/tree-position-safety
---

# 树位置安全：`tree add` 守卫、状态展示与 `sync` grounding

## Goal

`rola tree add` 遇到会替换、删除或进入 entry position 的路径时在 stderr 警告并跳过，只有 `--force` 才按现在的行为把它降级为普通文件或目录。`rola status` 和 `rola tree status` 在树的内容行下列出 position 变更并提示用 `rola track <PATH>` 记录。`rola sync` 在发布树版本前逐个 occurrence 校验 position：自己持有或新出现的 position 自动携带版本链和内容，其他账户持有则拒绝，版本关系不是前进则需 `--force`，本地链或内容不完整则拒绝发布。Vault 写入树版本时校验同样的 closure（index 全链 + store 内容）与 owner，不完整时返回新的 `EntryWrite::Ungrounded`，不写出悬空的 position pin。`rola sync --dry-run` 和失败结果列出 position 级子行并点名具体 position。

## Decisions

| Decision                | Value                                                                                                                                                                                                            | Why                                                                                             |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 计划位置                | `todo/plan-tree-position-safety/README.md`，`work-on: wip/tree-position-safety`，基线 `cf2704c`                                                                                                                  | 工作树干净；`todo/` 在 rolacs 中 gitignore，本次计划写入独立的 `todo` 仓库                      |
| 范围                    | `tree add` 守卫、`rola status` 与 `tree status` 展示、`sync` position grounding 三件一起做                                                                                                                       | 用户选定                                                                                        |
| `tree add` 跳过集合     | base 结构里该路径（或它的祖先）是 position，而本次暂存会替换、移除或向下进入该 position 时跳过；未改变的 position 是静默 no-op                                                                                   | 避免把无变化的 position 也报一遍，同时阻止内容改变、结构改变、丢失位置和进入树位置              |
| `tree add` 输出         | 每个被跳过的 position 在 stderr 打一行 `warn_line!`，整次运行打一行 `help_line!`；即使所有路径都被跳过也退出 0                                                                                                   | 用户确认“警告并跳过”                                                                            |
| `tree add --force`      | 使用全局 `--force`；带 `--force` 时绕过守卫，按当前 `stage_entry` 行为把 position 暂存为普通文件或目录，即脱离位置                                                                                               | 用户确认的副作用；继续遵守全局标识规则                                                          |
| `tree add` Rust 入口    | 保留 `stage_paths` 返回 `Vec<AddChange>` 供现有调用方与测试继续使用；新增 `stage_paths_with(..., force: bool) -> Result<StageOutcome, WriteError>`，`StageOutcome` 带 `changes` 和 `skipped`                     | 减少对内部测试与调用方的波及                                                                    |
| `tree add` C ABI        | `rola_write_tree_add` / `stage_paths_at` 增加 `force: bool`；`RolaWriteTreeAdd` 增加 `skipped_count` / `skipped_at`，新增 `RolaWriteTreeAddSkipped` 句柄与 `path` / `uuid` / `version` 访问器                    | 用户确认 C ABI 同步暴露 force 和 skipped；C# 与 C++ 包装同步更新                                |
| `rola status` 展示      | human drawing 在树的 content 行下按 position 变更逐行显示，用短 uuid/version head、彩色标记和本地化 change 词；JSON 的 `entries` 结构不变；有未暂存 position 时追加 `rola track <PATH>` 提示                     | 用户确认；完整值仍由结构化输出提供                                                              |
| `rola tree status` 提示 | 未暂存 change 中只要有 position，就追加 `tree.status.help_position`；`tree.status.help_stage` 仅在有普通文件未暂存或 untracked 时出现                                                                            | 避免把 position 继续指向会跳过它的 `tree add`                                                   |
| `sync` occurrence 校验  | 按 change 的 position occurrence 校验；Vault Layout 命名该 UUID 时以 Layout entry 的 owner 为准，否则用 position record 的 owner；owner 为 `None` 或当前账户可推进，其他账户为 `Refused`，`--force` 不越过持有者 | 与 `track` 的 `position_blocked`、`sync` 的 `decide` 一致                                       |
| `sync` 版本关系         | 新 pin 必须等于或后代于远端旧 pin（同路径旧树 position，缺失时用 Vault Layout entry 的 version）；否则树条目为 `Diverged`，需要 `--force`；远端旧树版本在本地不可读时跳过关系检查                                | 沿用 `Relations` 的 `LocalAhead`/`RemoteAhead`/`Apart` 语义；不阻塞远端树内容尚未下载的普通同步 |
| `sync` 本地 closure     | 本地 index 链不完整或本地 store 缺内容时，树条目为新的 `Kind::Ungrounded`，不发送；错误行点名相关 position                                                                                                       | 不把发布交给 Vault 拒绝来处理，dry-run 也能提前看到                                             |
| `sync` Vault 校验       | Vault 写入树版本前用 `rorolala_tree::closure` 校验该树版本全部可达 position 的版本链与内容，并校验变化 position 的 owner；失败返回新的 `EntryWrite::Ungrounded` 或 `EntryWrite::Refused`，不写 Layout            | 用户确认的硬保证；所有客户端都经过 Vault 的写入口                                               |
| `sync` 发布顺序         | 保持 `sync_index`、再 `carry_content`、最后写 Vault Layout 的顺序；`--no-index` / `--no-storage` 跳过必要传输时由 Vault 校验拒绝，不写出不完整的 pin                                                             | 现有 `sync_apply::apply` 的顺序已满足内容先于 Layout；校验补上强制保证                          |
| `sync` 计划子行         | `Entry` 新增 `positions: Vec<PositionMove>`，空时不序列化；`PositionMove` 带 `path`、`uuid`、`local_version`、`remote_version`、`kind`；dry-run 表格后打印缩进子行；失败行在有无均点名 position                  | 用户选择包含计划与结果的 position 子行                                                          |
| `sync` C ABI            | `WriteSyncEntry` 增加 `positions`，新增 `RolaWriteSyncPosition` 句柄与 `position_count` / `position_at` 访问器；同步更新 C# `SyncPlan.cs`、C++ `write_result.hpp` 与 `workspace_writer.hpp`                      | C ABI 结构跟着计划结构走；生成绑定由构建重新生成                                                |
| 退出码                  | 沿用 `EC_ERR_SYNC`、`EC_ERR_TREE_FAILED` 等现有常量；`tree add` 跳过时返回 0；不新增退出码常量                                                                                                                   | 没有新的可分支失败类别                                                                          |
| 生成文件                | 不手改生成文件；`modules/rola-sharp/RorolalaBinding.cs` 由 RolaSharp 构建目标重新生成，`dev/bindgen` 头由构建生成                                                                                                | 项目规则禁止手改生成文件                                                                        |
| Changelog               | 按 `changelog-entry` skill 写一条条目，覆盖 `tree add` 守卫、status 展示与 sync grounding                                                                                                                        | 规则要求完成改动后写 changelog                                                                  |

## Current state

- `src/write/tree.rs:132` 的 `stage_paths` 调用 `stage`，后者用 `base` 的 `pinned_positions` 和 `scan_positions` 扫描；改变后的 position 在扫描结构里变成普通 `File`/`Directory`，`stage_named` 和 `stage_scopes` 通过 `stage_entry` 把它暂存为 blob，`StageOutcome` 目前不存在。
- `src/write/tree.rs:514` 附近的 `stage_paths_at` 与 `WriteTreeAdd` / `WriteTreeAddChange` 是 C ABI 表面；`app/cli/rola/src/tree/cmd_tree_add.rs` 的 `tree_add` 还不接收 `ResForce`，`ResultTreeAdd` 只有 `actions`。
- `app/cli/rola/src/cmd_status.rs:1497` 的 `tree_reading` 用 `push_positions` 把 position 变更收进 `StatusEntryRecord`（`cmd_status.rs:1977`），但 human drawing（`cmd_status.rs:2587` 起）只画树的 content 行，注释说明 drawing 把 detail 留给 `rola tree status`。`StatusEntryRecord` 目前没有树归属字段。
- `app/cli/rola/src/tree/cmd_tree_status.rs` 的 `drawing` 对 unstaged change 一律给 `tree.status.help_stage` 提示；`app/cli/rola/src/tree/position.rs` 已有 `position::change` 的短 head 绘制与颜色角色。
- `src/write/sync.rs` 的 `plan` 只遍历 Layout entry，`Entry` 没有 position 子项；`Kind` 有 `Create` / `Send` / `Receive` / `Rewind` / `Diverged` / `Refused` / `Blocked` / `RemoteOnly` / `Mismatched` / `UpToDate`；`chain_store_keys`（`sync.rs:872`）已经会走树里的 position 版本链和内容，`Collected::tree` 在 `sync.rs:947` 递归 position。
- `modules/daemon/src/actions/layout_remote.rs:678` 的 `remote_transact` 只把 `&Layout`、输入、账户与 admin 交给同步 `decide` 闭包；`ActionWriteRemoteEntries` 在 `write_remote_entries.rs:96` 依次调用 `create_remote` / `set_remote`。`set_remote` 只检查被改 Layout entry 的 holder，不读树版本里的 position。
- `EntryWrite`（`layout_remote.rs:559`）与 `EntryWriteKind`（`write_remote_entries.rs:219`）目前有 `Written` / `Exists` / `Taken` / `Missing` / `Refused` / `Malformed` 六个结果；`sync_apply.rs:1373` 的 `write_reason` 负责把它们翻成失败行。
- `book/vcs-knowledge/tree.md:108` 说明 workspace 的 human drawing 不列 position；`tree.md:131` 说明 `tree add` 会把改变的 position 暂存为普通文件或目录并脱离它。文档需要跟新行为一致。
- 手写绑定文件：`modules/rola-sharp/Write/TreeWriter.cs:155`、`modules/rola-sharp/Write/SyncPlan.cs:28`、`modules/rola-plus-plus/include/rola_plus_plus/tree_writer.hpp:98`、`modules/rola-plus-plus/include/rola_plus_plus/write_result.hpp:144`、`modules/rola-plus-plus/include/rola_plus_plus/workspace_writer.hpp:56`、`modules/rola-sharp/Write/DaemonRequester.cs` 和 `modules/rola-plus-plus/include/rola_plus_plus/daemon_requester.hpp`。

## Steps

### S1. 增加共享的 closure 校验与键收集

- **Files**: `modules/tree/src/closure.rs`（新文件）、`modules/tree/src/lib.rs`、`src/write/sync.rs`（`chain_store_keys` 与 `Collected` 附近）
- **Change**:
    - 新建 `closure` 模块，公开：
        - `pub enum Missing { Version(Blake3Hash), Content(Key) }`。
        - `pub async fn closure_store_keys(index: &VCSIndex, store: Option<&StorageSet>, version: &Blake3Hash, expand_all: bool) -> Result<Vec<Key>, String>`：把现在 `src/write/sync.rs` 里 `Collected`、`chain_store_keys`、`base_of` 的遍历搬到这里；行为保持一致，树节点、文件内容、position 的版本链和 projection 都走一遍，`version` 自身在 `expand_all` 或等于 `head` 时展开树结构。
        - `pub async fn grounded(index: &VCSIndex, store: &StorageSet, version: &Blake3Hash) -> Result<Option<Missing>, String>`：从 `version` 走到 root，每一步都要求 `Version`、`Variant` 与 base version 在 index 中存在，缺少 index 对象返回 `Missing::Version`；对 `closure_store_keys(index, Some(store), version, true)` 的结果调用 `store.contains_keys`，缺少任意 key 返回 `Missing::Content`；全部齐全返回 `None`。
    - `modules/tree/src/lib.rs` 声明 `mod closure;` 并 `pub use closure::{Missing, closure_store_keys, grounded};`，所有公开项写 `missing_docs` 注释。
    - `src/write/sync.rs` 删除 `Collected` 与 `chain_store_keys` 的本地遍历，`pub async fn chain_store_keys` 改为调用 `rorolala_tree::closure_store_keys(index, store, &Blake3Hash::new(*head), expand_all).await`；保留 `store_of` 供 `sync_apply` 使用。
    - 在 `closure.rs` 的 `#[cfg(test)]` 写单测：完整树版本及 position 返回 `None`；删掉 position 的 version、variant 或内容 key 后分别返回 `Missing::Version` 或 `Missing::Content`。
- **Verify**: `cargo ci test -p rorolala-tree` 与 `cargo check -p librororala`
- **Status**: done 2026-12-18

### S2. `sync` 计划的 position 变化、grounding 判断与 plan 子行

- **Files**: `src/write/sync.rs`（`Kind`、`Entry`、`plan`、`local_entries`、`WriteSyncEntry` 与测试）、`app/cli/rola/src/cmd_sync.rs`（`kind_token`、`drawn_entries`）、`app/cli/rola/i18n/cmd_sync.yml`、`modules/rola-sharp/Write/SyncPlan.cs`、`modules/rola-plus-plus/include/rola_plus_plus/write_result.hpp`、`modules/rola-plus-plus/include/rola_plus_plus/workspace_writer.hpp`
- **Change**:
    - 在 `src/write/sync.rs` 加 `PositionKind`（`Create`、`Advance`、`Metadata`、`Remove`、`Refused`、`Diverged`、`Ungrounded`）和 `PositionMove { path, uuid, local_version, remote_version, kind }`，分别为 JSON 词写 `word()` / `from_word()`。
    - `Kind` 加 `Ungrounded`，`word` 为 `"ungrounded"`，加入 `from_word` 与 `kept` 的 `Up` / `Both` 分支。`Entry` 加 `#[serde(skip_serializing_if = "Vec::is_empty")] pub positions: Vec<PositionMove>`。
    - `plan` 增加 `store: Option<&StorageSet>` 参数；`SyncRequest::prepare` 把 `store.as_ref()` 传进去，更新 `sync.rs` 测试模块里全部 `plan(...)` 调用。
    - 在 `local_entries` 中，对 `kind` 为 `Create`、`Send`、`Diverged` 的 tree entry 计算 position 子项：用 `rorolala_tree::read_structure` 和 `pinned_positions` 读本地树版本和远端旧树版本（远端版本内容不可读时旧 map 为空）；比较同一路径的 `EntryRecord`，生成 `Create` / `Advance` / `Metadata` / `Remove` 的初始 `PositionMove`。检查顺序与结果：
        1. 本地 closure：对本地树版本调用 `rorolala_tree::grounded`（逐 position 版本诊断时对每个 position 版本调用同一个函数），缺失时把相关 position 标为 `Ungrounded`，树条目标 `Kind::Ungrounded`（优先级最高）。
        2. holder：若 `remote` Layout 有该 `Uuid` 的 entry，要求 `data.owner() == Some(me)`；否则 `record.owner()` 为 `Some(other)` 且 `other != me` 时拒绝，`None` 或自己允许；被拒绝的 position 标 `Refused`，树条目标 `Kind::Refused`。`Kind::Refused` 不被 `--force` 覆盖。
        3. 版本关系：若同路径旧位置有相同 `Uuid` 且旧 version 不同，用 `Relations::relation` 比较新 pin 与旧 pin（旧树位置缺失但 Vault Layout 命名该 `Uuid` 时比较 Layout entry 的 version）；结果不是 `LocalAhead` 时 position 标 `Diverged`，树条目标 `Kind::Diverged`，允许 `--force` 发送；旧版本无法比较时按 `Relations` 现有结果处理。
        - 树的最终 kind 取优先级 `Refused` > `Ungrounded` > `Diverged` > 原 kind；删除的位置只生成 `Remove`，不做 above 检查。
    - `WriteSyncEntry` 增加 `positions: Vec<WriteSyncPosition>`；新增 `#[lazyffi(export = RolaWriteSyncPosition)]` 句柄与 `path` / `uuid` / `local_version` / `remote_version` / `kind` 访问器，`WriteSyncEntry` 增加 `position_count` 与 `position_at` 访问器；`WriteSyncEntry::of` 复制 `entry.positions`。
    - `cmd_sync.rs` 的 `kind_token` 处理 `Kind::Ungrounded` 返回 `"ungrounded"`；`drawn_entries` 在表格渲染后对每个有 `positions` 的 entry 追加缩进子行，路径为树路径与 `position.path` 的组合（根路径不重复前缀），版本和 uuid 用 `crate::hash::hash_head` / `uuid_head`，缺失旧或新 pin 时写 `-`，kind 用 `PositionKind` 的 word，文案为 `sync.plan_position_line`。
    - `modules/rola-sharp/Write/SyncPlan.cs` 增加 `SyncPosition` record，`SyncEntry` 构造参数加 `IReadOnlyList<SyncPosition> Positions`；`SyncPlans.Read` 读取 `rola_write_sync_entry_position_at` / `_position_count` 并用 `Optional` 处理空版本。C++ `write_result.hpp` 加 `SyncPosition` 与 `SyncEntry::positions`，`workspace_writer.hpp` 的 `read_sync_entry` 用新 raw 函数填充。
    - `src/write/sync.rs` 与 `cmd_sync.rs` 测试覆盖：一个修改的 position 生成 `advance` 子行；缺失本地内容生成 `ungrounded`；其他账户持有生成 `refused`；旧 pin 分叉生成 `diverged`；FFI 的 `position_count` / `position_at` 返回同样数据。
- **Verify**: `cargo ci test -p librororala`、`cargo check -p rola`
- **Status**: done 2026-12-18

### S3. `sync` 结果、Vault 写入口校验与 `EntryWrite::Ungrounded`

- **Files**: `src/write/sync_apply.rs`（`Messages`、`apply_entries`、`record`、`write_reason`）、`modules/daemon/src/actions/layout_remote.rs`（`EntryWrite`、`remote_transact`、`remote_write`）、`modules/daemon/src/actions/write_remote_entries.rs`、`modules/daemon/src/actions/set_remote_version.rs`、`modules/daemon/src/actions/create_remote_entry.rs`、`modules/daemon/src/actions/remove_remote_path.rs`、`modules/rola-sharp/Write/DaemonRequester.cs`、`modules/rola-plus-plus/include/rola_plus_plus/daemon_requester.hpp`、`app/cli/rola/src/cmd_sync.rs`、`app/cli/rola/i18n/cmd_sync.yml`
- **Change**:
    - `EntryWrite` 加 `Ungrounded`；`write_remote_entries.rs` 的 `EntryWriteKind` 加 `Ungrounded`，更新 `From<EntryWrite>`、`EntryWriteOutcome::outcome` 和测试穷举；`DaemonRequester.cs` 的 `DaemonEntryWriteKind` 与映射、`daemon_requester.hpp` 的同名枚举与 `entry_write_kind_of` 同步加 `ungrounded`。
    - 把 `layout_remote::remote_transact` 和 `remote_write` 的 `decide` 闭包改为 async 形式并传入 `&ActionContext<'_>`：在 Vault 侧调用 `decide(&*ctx, &layout, crossed, me, admin).await`；更新 `create_remote_entry.rs`、`set_remote_version.rs`、`remove_remote_path.rs`、`write_remote_entries.rs` 四处闭包为 async 闭包。
    - 在 `write_remote_entries.rs` 增加 `async fn validate_tree_version(ctx: &ActionContext<'_>, layout: &Layout, id: Uuid, version: &Blake3Hash, me: &str, admin: bool) -> Result<Option<EntryWrite>, ActionError>`：读取 `ctx.current_vault()` 的 store 与 `local_index(ctx)`，用 `rorolala_tree::grounded(&index, &store, version)` 与 `read_structure` 校验新树版本 closure，缺失返回 `Some(EntryWrite::Ungrounded)`；用 `pinned_positions` 读新旧版本的 position，对变化的 position 按 S2 同样的 holder 规则（Vault Layout entry 优先，旧同路径 position 次之，新 record owner 其次）拒绝其他账户，返回 `Some(EntryWrite::Refused)`；通过返回 `None`。`ActionWriteRemoteEntries` 在写入 batch 前对每个 `create.kind == "tree"` 的创建和每个 Layout entry kind 为 Tree 的 set 调用它；预校验失败的结果按原顺序放进 outcomes，不调用 `create_remote` / `set_remote`。`set_remote_version.rs` 在目标 entry 是 tree 时也调用同一函数。
    - `sync_apply.rs` 的 `Messages` 加 `ungrounded`（默认英文见 User-facing text）与 `failed_position` 模板；`cmd_sync.rs` 从 `t!("sync.write_ungrounded")` 和 `t!("sync.failed_position")` 填充。`write_reason` 把 `EntryWrite::Ungrounded` 翻成 `messages.ungrounded`。
    - `sync_apply.rs` 增加失败行构造逻辑：`Kind::Ungrounded` 在 `apply_entries` 里像 `Refused` 一样直接记录失败；任何非 `Written` 的结果若 `entry.positions` 非空，就把每个 position 按 `messages.failed_position` 模板格式化（替换 `%{path}`、`%{uuid}`、`%{version}`、`%{kind}`，版本缺失写 `-`）并用 `", "` 连接后附在原因后；`content_of` 不对 `Kind::Ungrounded` 收集内容。
    - `write_remote_entries.rs` 加 exchange 测试：树版本 pin 一个 Vault store 缺内容的 position 返回 `EntryWriteKind::Ungrounded` 且 Layout 不变；pin 一个记录 owner 为其他账户且 Layout 不命名的 position 返回 `Refused`；完整且自己持有的 position 返回 `Written`。`sync_apply.rs` 测试断言失败行点名 position。
- **Verify**: `cargo ci test -p rorolala-daemon`、`cargo ci test -p librororala`、`cargo check -p rola`
- **Status**: done 2026-12-18

### S4. `tree add` 守卫、CLI、C ABI 与包装

- **Files**: `src/write/tree.rs`（`AddChange`、`StageOutcome`、`stage_paths`、`stage_paths_with`、`stage`、`stage_named`、`stage_scopes`、`stage_entry`、`stage_paths_at`、`WriteTreeAdd`、`WriteTreeAddSkipped`）、`app/cli/rola/src/tree/cmd_tree_add.rs`、`app/cli/rola/i18n/cmd_tree.yml`、`modules/rola-sharp/Write/TreeWriter.cs`、`modules/rola-plus-plus/include/rola_plus_plus/tree_writer.hpp`、`modules/rola-plus-plus/include/rola_plus_plus/write_result.hpp`、`tests/rola-sharp/WriteTests.cs`
- **Change**:
    - `src/write/tree.rs` 新增 `SkippedPosition { path: String, id: Uuid, version: Blake3Hash }` 和 `StageOutcome { changes: Vec<AddChange>, skipped: Vec<SkippedPosition> }`。`stage_paths` 保持签名并调用 `stage_paths_with(..., false)` 取 `changes`；`stage_paths_with` 接收 `force: bool`。`stage` / `stage_named` / `stage_scopes` 接收 `positions: &Positions`（来自 base 的 `pinned_positions`）与 `force`，并收集 `skipped`（以路径去重）。
    - 守卫规则：若 `entries` 中同一路径或某个祖先路径的 `TreeEntry::record()` 是 `Some`（base 的 position），且本次 `scan_positions` 的结果与该 entry 不同（内容改变、变成目录携带子项、要替换或丢失），在 `force == false` 时不写入/不移除该 entry，把该 position 记入 `skipped`；在 `stage_scopes` 里同样跳过子树下的子项与 `gone` 中的 position；`force == true` 时不做这些检查，按现有 `stage_entry` 行为暂存为普通文件或目录。未改变的 position 因 `known == Some(entry)` 走 no-op，不记 warning。
    - `stage_paths_at(directory, target, paths, include_ignored, force)` 更新签名并调用 `stage_paths_with`；`WriteTreeAdd` 增加 `skipped: Vec<WriteTreeAddSkipped>` 与 `skipped_count` / `skipped_at` 访问器；新增 `#[lazyffi(export = RolaWriteTreeAddSkipped)]` 结构，带 `path` / `uuid` / `version` 访问器；所有 FFI 文档注释更新；`WriteTreeAdd` 的 `_change_*` 保持。
    - `cmd_tree_add.rs`：`pub fn tree_add(args: EntryTreeAdd, force: &ResForce) -> Next` 读取 `force: bool` 放进 `StateTreeAdd`，handler 调用 `stage_paths_with(..., force)`；`ResultTreeAdd` 增加 `skipped: Vec<String>` 预格式化的警告行（handler 用 `tree.add.skipped_position` 填）；renderer 在 stdout 打印 `actions` 后，对每条 skipped 打 `r_eprintln!("{}", warn_line!(...))`，若 skipped 非空再打一次 `help_line!(t!("tree.add.skipped_help"))`；函数 doc comment 和 `tree.add.help` 说明跳过、`--force` 与副作用。
    - `TreeWriter.cs` 加 `TreeAddSkipped` record，`Add` 加 `bool force = false` 返回 `TreeAddResult(Changes, Skipped)`，读取新的 FFI 访问器；`tree_writer.hpp` 的 `add` 加 `bool force = false` 返回带 `changes` 与 `skipped` 的 `TreeAddResult`，`write_result.hpp` 加 `TreeAddSkipped` 与 `skipped`；更新 `tests/rola-sharp/WriteTests.cs` 的 `A_tree_path_is_staged` 使用 `add.Changes`。
    - `src/write/tree.rs` 单测：改变文件 position 被跳过且 staging tree 仍保留 `160000 entry`；`force = true` 后变为 `100644 blob`；改变 tree position 目录被跳过；丢失 position 的 `tree add .` 保留 base position；未改变 position 不产生 skipped；`stage_paths_at` 的 skipped 与 force 结果。
- **Verify**: `cargo ci test -p librororala`、`cargo check -p rola`、`cargo ci i18n`
- **Status**: done 2026-12-18

### S5. `rola status` 与 `rola tree status` 展示 position 变更

- **Files**: `app/cli/rola/src/cmd_status.rs`（`StatusEntryRecord`、`push_positions`、`render_result_status`、`probe_status_workspace`）、`app/cli/rola/src/tree/cmd_tree_status.rs`（`drawing` 的 hints 部分）、`app/cli/rola/src/tree/position.rs`（需要时加短 head 辅助）、`app/cli/rola/i18n/cmd_status.yml`、`app/cli/rola/i18n/cmd_tree.yml`
- **Change**:
    - `StatusEntryRecord` 加 `#[serde(skip)] tree: String`（存入 `tree.as_str()`），`push_positions` 填它；`probe_status_workspace` 的 `StatusEntryRecord` 构造器补 `tree: "Renders".to_owned()`（两条 fabricated entries 依次对应 `Renders` 树，若路径匹配需与 `tree.path` 一致）。结构化 JSON 字段保持不变。
    - `render_result_status` 的 content block 中，每个 `TreeContentLine` 打印完后遍历 `result.entries` 里 `entry.tree == tree.path` 的项：用与 `tree status` 相同的短 head 与颜色角色画一行，缩进比树行多两个空格，格式为 `status.entry_line`，`change` 由 `entry.change` 映射到 `status.entry_added` / `status.entry_modified` / `status.entry_deleted` / `status.entry_metadata` / `status.entry_type_changed` / `status.entry_renamed`，标记沿用 `ChangeKind` 的 `+` / `-` / `*` / `>` / `X` / `T` 含义（staged 与 unstaged 都显示，staged 用 GREEN，unstaged 用 YELLOW，deleted 用 RED，renamed 用 BLUE）。
    - 在 `render_result_status` 的 hints 区，若 `result.entries.iter().any(|entry| !entry.staged)`，追加 `help_line!(t!("status.help_track_entry").trim())`；保留现有 `status.help_track`。
    - `cmd_tree_status.rs` 的 `drawing` 里，`status.unstaged` 存在 `record.is_some()` 的 change 时追加 `help_line!(t!("tree.status.help_position").trim())`；`help_stage` 只在 `status.unstaged` 有 `record.is_none()` 的 change 或 `!status.untracked.is_empty()` 时出现。
    - `cmd_status.rs` 单测：`render_result_status` 的 probe 输出含 `Renders/doc.psd (entry ...@..., modified)` 与 `rola track <PATH>` 提示；`cmd_tree_status.rs` 测试覆盖只有 position 未暂存时不再出现 `rola tree add` 提示而出现 `rola track` 提示。
- **Verify**: `cargo ci test -p rola`、`cargo ci i18n`
- **Status**: done 2026-12-18

### S6. 集成测试：tree 里的 position 与 sync grounding

- **Files**: `tests/tree/src/main.rs`、`tests/sync-chain/src/main.rs`
- **Change**:
    - `tests/tree/src/main.rs` 增加 `position_safety(&rola, &ws, &mut checked)` 并在 `main` 的 `tweaking` 之后调用。用新目录 `guard` 建树：`tree init guard`、写入 `a.psd`、`tree add guard`、`track guard --message "first"`、`track guard/a.psd --message "position"`、`track guard --message "with position"`；改 `a.psd` 后 `tree add guard/a.psd` 断言退出 0、stderr 含 `Skipped` 与 `rola track`、`tree ls-staging-tree guard` 仍含 `160000 entry` 和 `a.psd`；`rola status` 与 `rola tree status guard` 断言 stdout 含 `guard/a.psd`、`entry`、`modified` 与 `rola track`；`tree add guard/a.psd --force` 断言 stdout 含 `updated`、`ls-staging-tree` 变为 `100644 blob`，随后 `tree reset guard` 恢复。
    - `tests/sync-chain/src/main.rs` 增加 `position_grounding(&first, &second, &data, &mut checked)` 并在 `tree_chain` 之后、`held_by_another` 之前调用，复用仍在服务的 Vault：在 `first` 建新树 `pos-tree`、写入 `a.psd`、`tree init` / `add` / `track pos-tree --message "tree"`、`track pos-tree/a.psd --message "position"`、`track pos-tree --message "positioned"`；改 `a.psd`、`track pos-tree/a.psd --message "v2"`、`track pos-tree --message "v2"`；`sync --dry-run` 断言 stdout 含 `pos-tree/a.psd` 与 `advance`；`sync` 断言退出 0；`sync --no-storage --up-only` 在制造一个新 position 版本后断言退出 `EC_ERR_SYNC` 且失败行含 `pos-tree/a.psd`、`ungrounded`（或 Vault 拒绝文案）；确认 Vault Layout 的 `pos-tree` version 未被这次失败改掉。用 `second` 或 `fetch` + `bring` 验证同步后的树内容可被另一个 Workspace 拿到。
- **Verify**: `cargo ci integration-test`
- **Status**: done 2026-12-18

### S7. 文档、changelog 与导出

- **Files**: `book/vcs-knowledge/tree.md`、`book/concepts/ownership.md`（如需说明 sync 的 owner 规则）、`dev/CHANGELOG-DETAILS.md`、`CHANGELOG.md`、`build/`（导出输出）
- **Change**:
    - `book/vcs-knowledge/tree.md` 的 “Reading a tree” 段把“human workspace drawing 不列 position”改为列出 position 行与 `rola track` 提示；把“`rola tree add` on a changed position stages it as the plain file or directory”改为警告并跳过、`--force` 才脱离；在 “Ownership and the Layout” 或 “Carrying positions” 加一段说明 Vault 接受树版本前要求 position 的版本链和内容在 index 和 store 中完整，以及 sync 对 position 的 owner/关系检查。`book/concepts/ownership.md` 补一句 tree position 的 sync owner 规则。
    - 加载 `changelog-entry` 技能，按它执行 `cargo changelog write-reset`，在 `__CHANGELOG_DRAFT.md` 写一条 `feat`，覆盖 `tree add` 守卫、`rola status` / `tree status` 展示与 `sync` position grounding，然后运行 `cargo changelog write` 生成摘要，不手改 `CHANGELOG.md`。
    - 依次运行 `cargo dev export-lib`、`cargo dev export-cli`、`cargo dev export-book`，把改动的库、CLI 和内置 book 重新放到 `build/`，供用户直接验证；生成绑定文件随这些命令更新。最后运行 `python dev/clean-up/clean-up-worktree.py` 整理正在工作的树。
- **Verify**: `cargo changelog get-version` 后检查 `dev/CHANGELOG-DETAILS.md` 与 `CHANGELOG.md` 的新条目；`cargo dev export-lib`、`cargo dev export-cli`、`cargo dev export-book` 成功；`python dev/clean-up/clean-up-worktree.py`
- **Status**: done 2026-12-18

## User-facing text

以下文本是最终文案，实现时直接复制到对应 i18n 与新测试。

`app/cli/rola/i18n/cmd_tree.yml`：

```yaml
tree:
    add:
        help:
            en: |
                "# Stage work of a tree"
                {add} <PATH>... [--include-ignored] [--force]
                "Entry positions are skipped with a warning; `--force` stages them as plain files or directories and detaches the position"
            zh-CN: |
                "# 暂存一棵树中的工作"
                {add} <路径>... [--include-ignored] [--force]
                "条目位置会被警告并跳过；`--force` 会把它们暂存为普通文件或目录并脱离位置"
        skipped_position:
            en: "Skipped `%{path}`: it is an entry position (%{uuid}@%{version}); use `rola track %{path}` to record it"
            zh-CN: "已跳过 `%{path}`：它是条目位置（%{uuid}@%{version}）；请用 `rola track %{path}` 记录它"
        skipped_help:
            en: "Use `--force` to stage the position as a plain file or directory and detach it"
            zh-CN: "使用 `--force` 可将该位置暂存为普通文件或目录并脱离它"
    status:
        help_position:
            en: "Use `rola track <PATH>` to record a change at a tree position"
            zh-CN: "使用 `rola track <路径>` 记录树内位置的变更"
```

`app/cli/rola/i18n/cmd_status.yml`：

```yaml
status:
    entry_added:
        en: added
        zh-CN: 新增
    entry_modified:
        en: modified
        zh-CN: 已修改
    entry_deleted:
        en: deleted
        zh-CN: 删除
    entry_metadata:
        en: metadata
        zh-CN: 元数据
    entry_type_changed:
        en: type changed
        zh-CN: 类型改变
    entry_renamed:
        en: renamed
        zh-CN: 重命名
    entry_line:
        en: "%{path} (entry %{uuid}@%{version}, %{change})"
        zh-CN: "%{path}（条目 %{uuid}@%{version}，%{change}）"
    help_track_entry:
        en: "Use `rola track <PATH>` to record a change at an entry position"
        zh-CN: "使用 `rola track <路径>` 记录树内条目的变更"
```

`app/cli/rola/i18n/cmd_sync.yml`：

```yaml
sync:
    write_ungrounded:
        en: a position this tree pins is missing from the Vault's index or store
        zh-CN: 这棵树 pin 的位置在保险库的索引或存储中缺失
    plan_position_line:
        en: "  %{path}  entry %{uuid}@%{from} -> %{to} (%{kind})"
        zh-CN: "  %{path}  条目 %{uuid}@%{from} -> %{to}（%{kind}）"
    failed_position:
        en: "%{path} entry %{uuid}@%{version} (%{kind})"
        zh-CN: "%{path} 条目 %{uuid}@%{version}（%{kind}）"
```

`tree.status.help_position` 与 `tree.add.*` 一起属于 `cmd_tree.yml`；`status.help_track_entry` 与 status 的新增词属于 `cmd_status.yml`。`sync.plan_position_line` 与 `sync.failed_position` 的 `kind` 使用 `PositionKind::word()` 的 `create` / `advance` / `metadata` / `remove` / `refused` / `diverged` / `ungrounded`，与现有 plan 表的 kind 词一致，不另做翻译。`tree add` 的 skipped 警告行由 `tree.add.skipped_position` 填入路径、uuid 与版本；`skipped_help` 整次运行只打一次。

## Verification

实现完成后按 `cargo ci check` 的步骤顺序执行触及的检查：

1. `cargo ci fmt`
2. `cargo ci fmt-check`
3. `cargo ci i18n`，覆盖新增键与中英文文案
4. `cargo ci test`，覆盖 `rorolala-tree`、`librororala` 根包、`rorolala-daemon` 与 `rola` 的单测
5. `cargo ci generated`，确认 daemon 的生成模块和 schema 未漂移
6. `cargo ci cpp-header`，确认 C ABI 改动后的 C++ 层仍可编译
7. `cargo ci clippy`
8. `cargo ci doc`，覆盖新增 `missing_docs` 的公开项与 FFI
9. `cargo ci integration-test`，覆盖 `tests/tree` 与 `tests/sync-chain` 新用例
10. `cargo ci dotnet-lint`
11. `cargo ci dotnet-check`，RolaSharp 构建会重新生成 `modules/rola-sharp/RorolalaBinding.cs`，提交生成后的文件

另在实现过程中对每个修改或新建的文本文件运行 `python .agents/skills/write-documents/scripts/check_symbols.py <files>`。最后按 S7 运行 `cargo dev export-lib`、`cargo dev export-cli`、`cargo dev export-book` 与 `python dev/clean-up/clean-up-worktree.py`。

## Out of scope

- 硬链接或 `.rola/` 单文件共享同一 UUID 的模型；本次保持每个 occurrence 独立普通文件。
- Vault Layout 对只有 tree position 的 UUID 建立全局 head 或全局 owner 记录；沿用 Layout entry 优先与 position record 兜底的规则。
- `rola bring` 或 `tree refresh-entries` 的新行为；它们只保持现有测试通过。
- Desktop UI 的 position 绘制改动；`rola status --json` 与命令输出先对齐。
- 已有 `fmt`、`clippy`、`dotnet` 之外的清理重构，以及与本任务无关的 book 文章改动。
- 归档或删除旧的 `todo` 计划。

## Revisions

| Date       | Base    | What changed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-18 | cf2704c | First draft: 三件一起的范围、默认行为确认、步骤与最终中英文文案，`Open questions` 为空。                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 2026-12-18 | cf2704c | `remote_write`/`remote_transact` 的 `decide` 闭包与 `validate_tree_version` 改为接收 `&mut ActionContext<'_>`：`ActionContext` 不是 `Sync`，跨 await 的 `&ActionContext` 无法让 action 的 future 满足 `Send`。                                                                                                                                                                                                                                                                                                                        |
| 2026-12-18 | cf2704c | 实现细节：`sync_apply` 的失败行把树路径与 `position.path` 组合，使失败行点名 `pos-tree/a.psd`；`position_grounding` 在记录第一个带 position 的树版本后先 sync 一次，使 v2 的 position 变更在计划中为 `advance` 且 Vault 已持有旧版本，失败后用 `second` 的 fetch 与 bring 验证 Vault 仍持有旧版本；`tests/tree` 对 `tree status` 断言 `a.psd`、`entry`、`rola track` 且无 `rola tree add`，`modified` 在 `rola status` 输出断言；`tests/cli` 的 workspace 绘制断言从“不列 position”改为列出 `tree/plain.txt` 的 `entry` 行与短 head。 |

## Open questions
