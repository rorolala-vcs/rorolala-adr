---
base-commit: 63e3062
date: 2026-12-15
work-on: wip/pref-optimize
---

# 常用 CLI 路径性能审计修复计划

## Goal

把 `todo/audit-performance/AUDIT-2026-12-15-053208.md` 中的 AD-001 到 AD-012 全部落入可验证的代码改动。完成后，`status`、`track`、`align`、`sync`、`fetch --with`、`bring`、tree 命令、`layout entries` 不再支付审计中记录的全树重复扫描、重复哈希、重复打开 fetched copy、重复 cache 写入、逐目录节点交换与线性去重成本。所有改动保持现有命令行语义，唯一新增的界面是 `rola status --no-cache` 和库侧 `StatusReadOptions`，详见 Decisions。

## Decisions

| Decision                 | Value                                                                                                         | Why                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 范围                     | AD-001 到 AD-012 全部 12 条                                                                                   | 用户确认全部覆盖，按模块分组为可独立验证的步骤                                        |
| 分支                     | `wip/pref-optimize`                                                                                           | 用户指定                                                                              |
| `rola status` cache      | 默认写入现有 workspace cache，`--no-cache` 抑制                                                               | 用户确认：CLI 默认写 cache，显式 flag 关闭                                            |
| 库 API cache             | 新增 `StatusReadOptions { pub cache: bool }` 和 `Status::read_with`；`Status::read` 保持默认不写，C ABI 不变  | 用户确认：库调用方显式打开，避免改变 FFI 与现有调用方                                 |
| 单路径 `status`          | 文件是否 modified 走单路径校验，不调用整工作区 `tree_diff`                                                    | AD-002；避免随工作区文件数增长                                                        |
| fetched copy 与 standing | 一次 `Status::read_with` 只打开一次 copy，只计算一次 `every`，由 standing 结果派生 `wrong_base` 并供 CLI 复用 | AD-005；避免重复打开和重复走版本链                                                    |
| Windows stamp            | 保留 change time 与 identity，改用 metadata-only 句柄查询                                                     | AD-001；保留 cache 正确性，不改变 stamp 字段语义                                      |
| Layout WAL compact       | 每个 Layout 第一次执行写入时按 daemon 同阈值自动 compact，不新增命令或 flag                                   | 用户确认；只由写路径触发，`COMPACT_AT = 1 MiB`、`LOG_PER_SNAPSHOT = 1` 与 daemon 共用 |
| `fetch --with` index     | 有 `--with` 时不再在 `fetch --with` 前默认执行全量 down index，缺失版本由 `SyncGate` 做一次 down              | 用户确认；保持无 `--with` 的 `layout fetch` 原有行为                                  |
| `bring` index            | index 同步改为 `SyncDirection::Down`，且只在缺失目标版本时执行                                                | 用户确认；bring 不向上游推送 index                                                    |
| tree pack fsync          | 保留 `finish_pack` 的 `sync_all` 与目录同步                                                                   | AD-008 的持久化取舍不删；只消除重复扫描与逐节点写入                                   |
| index 同步协议           | 在内部协议交换索引摘要，按摘要只交换缺失 pack 与 loose key；不改变 `RolaDaemonSyncIndexAllRequest`            | AD-009；减少全量键表与逐键 `contains_keys` 成本                                       |
| `Sources` 远端检查       | 用只查询目标键的内部 presence action 取代全量远端键列表                                                       | AD-006；避免为少量对象列出远端全部键，同时保留多候选 Vault 的部分命中语义             |
| 用户可见文案             | 只新增 `--no-cache` 的 help 与 completion 文案，最终中英文见 S3                                               | 项目规则要求计划写死文案；其余改动不改变命令、flag 或输出                             |

## Steps

### S1. `modules/workspace-analyze`：Windows metadata-only stamp 与只读读取延迟 untracked 哈希（AD-001，AD-010 前半）

- **Files**: `modules/workspace-analyze/src/stamp.rs:111-112`，`:165-211`；`modules/workspace-analyze/src/tree_diff.rs:233-522`
- **Change**: `stamp::details` 在 Windows 上把 `fs::File::open(disk)` 改为使用 `OpenOptions` 设置 `access_mode(FILE_READ_ATTRIBUTES)` 的 metadata-only 句柄，继续调用 `GetFileInformationByHandleEx(FileBasicInfo)` 与 `GetFileInformationByHandle`，保留 `change` 与 `identity`，不改变 `Stamp` 字段、序列化格式或比较语义。`tree_diff_with` 把 `lost`、`lost_trees`、`untagged`、`untagged_trees` 的计算提前到逐文件读取之前：只对 `tracked_files` 的变更 stamp 文件读取与哈希；当 `remember == false` 且 `lost` 与 `lost_trees` 都为空时，跳过 `untagged` 文件的读取与哈希，`current` 中不插入这些路径；当 `remember == true` 或存在 lost 时保持现有读取与缓存行为。`likeness` 与 digest 配对在没有 lost 时不会触及未读的 untracked。为 `stamp.rs` 在 Windows 下增加元数据字段一致性测试，为 `tree_diff.rs` 增加「无 lost 的只读读取不读取 untracked，有 lost 时仍识别强移动」测试。
- **Verify**: `cargo test -p rorolala-workspace-analyze --all-features`
- **Status**: done 2026-12-16

### S2. `modules/status`：一次 fetched copy、一次 `every`、版本链比较缓存与 `StatusReadOptions`（AD-005，AD-010 库侧）

- **Files**: `modules/status/src/status.rs:205-275`，`:296-411`，`:442-445`，`:649-661`；`modules/status/src/ownership.rs:32-37`，`:77-139`；`modules/status/src/base.rs:60-119`，`:145-180`，`:211-236`，`:246-292`；`src/status.rs:45-68`；`modules/status/src/lib.rs`
- **Change**: 新增公开 `StatusReadOptions { pub cache: bool }` 及公开文档，`Status::read_with(workspace, layout, me, index, rules, options)`；`Status::read` 委托 `Status::read_with` 且 `cache: false`，`src/status.rs::locate_status` 的 C ABI 保持调用 `Status::read`。`read_with` 只调用一次 `vault_copy(workspace)` 得到 `Option<Layout>`，把该 copy 引用传给 `ownership::split` 的新内部入口和 `wrong_base`；`split`、`unowned` 保留原有公开签名并转调共享入口。`standing` 只调用一次 `base::every`，结果既填入 `Status::standing`，又用于生成 `wrong_base`：只对 `modified` 中的路径筛选 `Relation::Behind` 或 `Relation::Apart`，`modified` 为空时直接得到空列表。`base.rs` 增加本次读取内共享的 `Chain` 缓存（按键缓存已读的 `Version` 与 `Variant`，并按 `(local, upstream)` 缓存 `compare` 结果），`every` 与 `apart` 的链读取复用该缓存；`distance_to` 与 `read_version` 不改写返回字段。`read_with` 在 `options.cache == true` 时使用会写缓存的 `tree_diff_remembering` 路径，在 `false` 时使用不写缓存的 `tree_diff`，写回时保留每个 `Entry` 原有的 `agreed` 值。
- **Verify**: `cargo test -p rorolala-status --all-features`，`cargo test -p librororala --all-features`；新增测试覆盖 `Status::read` 不创建 cache、`read_with(StatusReadOptions { cache: true })` 写 cache 且 `wrong_base`、`standing` 与原实现一致，以及 fetched copy 存在时只计算一次 standing。
- **Status**: done 2026-12-16

### S3. `rola status`：单路径 `editing` 不扫描全工作区，接入 `--no-cache`（AD-002，AD-010 CLI 侧）

- **Files**: `modules/workspace-analyze/src/tree_diff.rs` 新增公共单路径读取函数；`app/cli/rola/src/cmd_status.rs:85-134`，`:152-212`，`:217-389`，`:507-617`，`:1047-1060`，`:1243-1281`；`app/cli/rola/i18n/cmd_status.yml:3-53`
- **Change**: 在 `modules/workspace-analyze/src/tree_diff.rs` 增加 `pub fn modified_at(layout: &Layout, workspace: &Workspace, path: &LayoutPath) -> Result<bool, TreeDiffError>`：读取 `cache_path` 的 cache 条目，按 `/` 的相同规则过滤 `Merging::read(root).ignored(layout)`，在 stamp 未变且可复用时复用 digest，在 stamp 变化或缺失时只读取并哈希 `path`，再与 cache 的 `agreed` 比较。`cmd_status.rs::editing` 的文件分支改为调用 `modified_at`，不再调用整工作区 `tree_diff`；tree 分支保持现有 tree 自身读取。`lookup` 侧把 `ResLookback::source()` 传入 `chain_of_target`，当 `--no-source` 隐藏来源胶囊时跳过 `sources_of` 的 variant graph 构建。新增 `ARG_NO_CACHE: PickerArg<'static, Flag> = arg![no_cache: Flag]`，在 `status` 命令的 `pick`、`help`、`complete_status` 与 `StateStatus` 中接入，`handle_status` 调用 `Status::read_with(..., StatusReadOptions { cache: !state.no_cache })`。在 `app/cli/rola/i18n/cmd_status.yml` 增加以下最终文案，并在 help 的 `:FLAGS` 列表加入 `(--no-cache)` 行：
    - `status.complete.no_cache` en: `Do not write verified file stamps and digests to the workspace cache`
    - `status.complete.no_cache` zh-CN: `不把验证过的文件时间戳与摘要写入工作区缓存`
    - help en 行: `(--no-cache) "Do not write verified file stamps and digests to the workspace cache"`
    - help zh-CN 行: `(--no-cache) "不把验证过的文件时间戳与摘要写入工作区缓存"`
- **Verify**: `cargo test -p librororala --all-features`，`cargo test -p rola --all-features`，`cargo ci i18n`；在 `tests/cli/src/main.rs` 增加单路径 `status` 不随未相关大文件数量的用例，以及 `status` 默认生成 cache、`status --no-cache` 不写 cache 的用例。
- **Status**: done 2026-12-16

### S4. `modules/tree` 与 `tree_reading`：规则读取并入单次扫描、`compare` 复用 `TreeNodes`、循环外加载规则（AD-007）

- **Files**: `modules/tree/src/rules.rs:43-61`，`:122-180`；`modules/tree/src/scan.rs:57-71`，`:173-260`；`modules/tree/src/tree.rs:331-370`，`:378-407`；`modules/tree/src/status.rs:137-200`；`app/cli/rola/src/cmd_status.rs:1460-1544`
- **Change**: 在 `modules/tree/src/scan.rs` 把目录内 `.rolaignore` 的读取并入 `scan_positions` 的目录遍历：进入目录时读取该目录的 `.rolaignore`，把规则压入当前扫描规则栈，再对该目录条目调用 `ignored`；错误类型与 `TreeRules::load` 保持一致。保留 `TreeRules::load` 供独立规则读取方使用，但 `Tree::scan`、`Tree::scan_pinned`、`Tree::scan_positions`、`Tree::status`、`src/write/track.rs::commit_tree` 与 `src/write/tree.rs::stage` 改为走这条单遍历入口，不再先调用 `TreeRules::load` 再遍历整棵树。`modules/tree/src/status.rs::compare` 为 `recorded`、`staged`、`work` 各构造一次 `TreeNodes`，新增 `difference_nodes` 复用这三个节点树；`recorded == staged` 时跳过第一段 `difference` 与对应 rename 检测，`staged == work` 时跳过第二段 `difference` 与对应 rename 检测，输出顺序与字段保持不变。`cmd_status.rs::tree_reading` 在循环外调用一次 `crate::ignore::rules(held, include_ignored)`，循环内把规则克隆传给 `tree.status`，不再为每个 tree 重新读取规则文件。外层 workspace 遍历与 tree 遍历合并留给后续跨模块改动，本次不改变 `modules/workspace-analyze/src/scan.rs::nested` 的职责。
- **Verify**: `cargo test -p rorolala-tree --all-features`，`cargo test -p rola --all-features`；新增测试覆盖单次规则扫描与 `TreeRules::load` 结果一致、clean tree 的 `compare` 不重复构建节点且结果不变，以及在多 tree fixture 上 `tree_reading` 只加载一次 workspace ignore 规则。
- **Status**: done 2026-12-16

### S5. `src/write/track.rs`：单文件 `track` 复用 tree_diff 读数、去掉收尾全树扫描（AD-003）

- **Files**: `modules/workspace-analyze/src/tree_diff.rs` 新增带读数的入口；`src/write/track.rs:817-890`，`:934-1139`，`:1542-1665`，`:1693-1901`，`:1978-2011`
- **Change**: 在 `modules/workspace-analyze/src/tree_diff.rs` 增加内部或公共入口，返回 `TreeDiff` 与本次读取得到的 `BTreeMap<LayoutPath, Entry>`（含 `stamp`、`digest`、`spans`、`agreed`），现有 `tree_diff` 与 `tree_diff_remembering` 委托它并保持返回类型不变。`track::batch::planned` 使用该入口，只把 `Plan` 需要的 `modified`、`untracked`、`renamed` 目标与 `lost` 旧条目的读数保留在 `Plan` 中。`Changed` 增加计划时的读数；`enumerate` 先读取文件元数据，stamp 与计划读数一致时复用 digest 与 spans，不一致时才 `key_of_file` 重新哈希；`write` 仍调用一次 `store.put_file`，若返回 digest 与计划 digest 一致则复用 spans，否则回退一次 `entry_of`；`remember` 用 `committed` 的 digest 与上述 spans/stamp 写入缓存，不再对已读文件重新打开。删除 `applied` 末尾无条件的 `tree_diff_remembering` 全树调用，改为只更新 `committed`、`diff.modified`、`diff.untracked`、`diff.renamed` 目标与 `diff.lost` 对应的 cache 条目，一次读 cache、一次写 cache；当 `diff` 与 `committed` 都为空时跳过 cache 写入。保持 `track` 在 plan 与 apply 之间文件发生变化时的重新读取与校验语义。
- **Verify**: `cargo test -p librororala --all-features`；在 `src/write/track.rs` 增加单文件修改、无改动、移动后编辑、新增未跟踪文件四类测试，确认 cache 的 `agreed`、`spans` 与移动识别结果不退化；`tests/cli` 的 `track` 用例通过。
- **Status**: done 2026-12-16

### S6. `src/write/align.rs`、`src/write/journal.rs` 与 `cmd_align`：无改动不哈希全树、共享 runtime、恢复 cache 一次写入（AD-004）

- **Files**: `app/cli/rola/src/cmd_align.rs:333-421`；`src/write/journal.rs:409-525`；`src/write/align.rs:413-502`，`:590-694`，`:1148-1200`，`:1320-1327`，`:2738-2816`，`:2908-3058`，`:3662-3675`，`:3721-3763`
- **Change**: 在 `src/write/align.rs` 增加 `FileEffect` 收集器（`path`、`before`、`after`），由 `Settled` 返回，只在文件实际被写入、删除或重命名时记录受影响路径：在 `write_stored`、`write_tree_entry`、`restore_tree`、`restore_move` 以及 `entry_restore_file`、`entry_move`、`entry_delete` 等实际执行文件系统写入的位置，用同一个 helper 在写入前读取 `content_of`、写入后读取 `content_of`；`restore_move` 同时记录移动的两端。`cmd_align::handle_align` 删除 settle 前后的两次 `FileStates::under(&target)`，改为把 `Settled.files` 中 `before != after` 的路径按路径顺序写入 `journal.record(Effect::File { .. })`。`Carry` 增加一个 `tokio::runtime::Runtime` 引用并在 `handle_align` 与 `AlignRequest::run` 中各创建一次；替换 `src/write/align.rs` 内全部 `Runtime::new` 调用（`:1555`，`:2148`，`:2234`，`:2320`，`:2347`，`:2757`，`:2930`，`:3169`，`:3269`，`:3667`），让恢复多个文件共用同一个 runtime。`Content` 增加 `restored: RefCell<BTreeSet<LayoutPath>>` 与 `runtime` 引用；`remember_restored` 只收集路径，新的 `flush_restored` 在 `settle_outcome` 成功返回前读取一次 cache、逐个 `entry_of` 插入、写回一次 cache，不再每恢复一个文件读写整份 cache。`after_tree` 在读取差异时使用不写 cache 的 `tree_diff`；只有当 `Outcome` 实际写入文件时才通过收集到的路径更新 cache 一次，无改动的 restore 不写 cache、不写 journal。
- **Verify**: `cargo test -p librororala --all-features`；新增无改动目录 restore 不写 journal 和 cache、单文件 restore 与多文件 restore 的 `Effect::File` 与 cache 结果等价、移动和删除恢复的 before/after 记录测试；`tests/cli` 的 `align` 用例通过。
- **Status**: done 2026-12-16

### S7. `src/write/track.rs`、`src/write/tree.rs`、`modules/tree` 与 `modules/storage`：tree 的 track 与 add 复用扫描结果、批量写节点与 baseline（AD-008）

- **Files**: `src/write/track.rs:2565-2765`；`src/write/tree.rs:167-278`；`modules/tree/src/staging.rs:162-224`，`:440-480`；`modules/tree/src/baseline.rs:244-285`；`modules/storage/src/set.rs:812-824`，`:851-869`；`modules/storage/src/protocols/rorolala/pack.rs:795-809`
- **Change**: 在 `modules/tree/src/staging.rs` 增加 staging 扫描缓存文件（新常量名 `STAGED_SCAN_CACHE`）及 `read_scan_cache`、`write_scan_cache`，`src/write/tree.rs::stage` 在 `tree.scan_positions` 成功后写入 `scanned.cache`。`src/write/track.rs::commit_tree` 在 `staged` 存在时读取 staging 扫描缓存并复用它作为 baseline entries，不再调用 `tree.rules` 与 `tree.scan_positions`；缓存缺失时才回退到一次扫描。把当前调用 `scan_positions` 的位置移到「无 staged 且已有 recorded 且 description 为空」的提前返回之后，使无 staged、无 description 的记录不再扫描整棵树；无 staged、需要首次记录时仍扫描一次。`TreeNodes::from_structure` 后的逐节点 `store.write_tree` 改为一次 `StorageSet::write_trees(&[(Key, Vec<u8>)])`，在 `modules/storage/src/set.rs` 用 `RorolalaStorage::begin_batch`、`Batch::add_tree`、`Batch::publish` 写入一个 tree pack；`pack.rs::finish_pack` 的 `sync_all` 与目录同步保持不变。`modules/tree/src/baseline.rs` 增加 `write_with_entries(&structure, &version, &cache)`，一次调用写 baseline record 与 entries；`commit_tree` 用它替换分开的 `write_structure` 与 `write_entries` 调用。
- **Verify**: `cargo test -p rorolala-tree --all-features`，`cargo test -p rorolala-storage --all-features`，`cargo test -p librororala --all-features`；新增测试覆盖 staged 缓存命中后 commit 不重新扫描、缓存缺失时回退路径正确、批量写树节点后 `TreeReader` 与 `TreeNodes` 结果一致、baseline record 与 entries 一致；`tests/tree` 集成套件通过。
- **Status**: done 2026-12-16

### S8. `src/fetch.rs`、`src/write/fetch_with.rs`、`src/write/bring.rs` 与 CLI：按需 down index、直接请求缺失键、批量树节点（AD-006）

- **Files**: `app/cli/rola/src/layout/cmd_layout_fetch.rs:333-383`；`app/cli/rola/src/cmd_bring.rs:682-712`；`src/fetch.rs:152-225`，`:285-401`，`:430-603`；`src/write/fetch_with.rs:245-280`，`:842-953`，`:1376-1428`；`src/write/bring.rs:224-300`，`:1041-1080`；新增 `modules/daemon/src/actions/remote_presence.rs`；`modules/daemon/src/registry.rs:57`，`modules/daemon/src/action.rs:349-356`
- **Change**: `cmd_layout_fetch` 只在 `state.with.is_empty()` 时执行原有的全量 down index；带 `--with` 时跳过这段预同步，让 `fetch_with` 的 `SyncGate` 在确实缺失版本时执行一次 `SyncDirection::Down`。在 `src/write/fetch_with.rs` 增加接收已打开 `Workspace`、`Account`、`Reached`、`StorageSet`、`VCSIndex` 与一个 `Runtime` 的内部入口，`cmd_layout_fetch` 复用已打开的 workspace、account、layout、store、index 与 runtime，`FetchWithRequest::fetch_with` 保留为打开后转调的公开包装。在 `modules/daemon/src/actions` 增加内部 `remote-presence` action（输入为目标键列表，输出为每个键是否持有的位图），在 `registry.rs` 与 `action.rs` 注册，但不加 C ABI export 或 FFI 请求结构体。`src/fetch.rs::Sources` 删除 `ListRemoteRequest` 导入、`keys_of` 与全量 `Asked.held` 列表，`ask` 改为只对本次 `left` 这个目标键列表调用 presence action 并缓存每个候选对本次目标键的持有位图；`chooser` 继续按覆盖数选择候选，`carry` 仍用 `sync-hashes` 传输实际键。`bring` 每次只查询和请求当前缺失键，保留 `took` 计数、并发、进度与多候选 Vault 的部分命中回退语义。`Sources::bring_tree` 改为按层收集所有缺失节点键后一次 `self.bring`，重新读取并展开下一层；新增 `bring_trees(store, roots: &[Key])` 在多个根之间共享同一批请求，`bring_structure` 与 `FetchWith::structure` 收集同层所有 tree projection 根后批量调用。`src/write/bring.rs::BringRequest::run` 与 `cmd_bring::pull` 改为先解析目标，收集目标版本与 variant 键，在本地 index 缺失时才以 `SyncDirection::Down` 同步；`pull_index` 同样改为 `Down`，不再执行 `SyncDirection::Both` 的全量同步。
- **Verify**: `cargo test -p rorolala-daemon --all-features`，`cargo test -p librororala --all-features`，`cargo test -p rola --all-features`；新增测试覆盖：presence action 只返回目标键位图、单个 key 的 fetch 不调用远端列表、两个候选 Vault 时只向持有者请求、`bring_tree` 对多目录树只发起一层一次请求、已有本地 index 的 bring 不发起同步、缺失版本的 bring 只向 Vault 做 down 同步、`fetch --with --no-index` 仍按原语义拒绝缺失版本；`tests/fetch-with`、`tests/cli` 与 `tests/sync-chain` 通过。
- **Status**: done 2026-12-16

### S9. `src/write/sync.rs`、`sync_apply.rs`、daemon `sync_index.rs` 与 `cmd_sync`/`refresh`：索引摘要交换、跳过空计划与共享 refresh（AD-009）

- **Files**: `modules/workspace-analyze/src/tree_diff.rs` 新增只取 modified 的读取；`src/write/sync.rs:274-331`；`src/write/sync_apply.rs:239-318`，`:552-569`，`:585-620`；`modules/daemon/src/actions/sync_index.rs:77-133`，`:173-255`；`app/cli/rola/src/cmd_sync.rs:494-524`，`:584-641`；`src/write/refresh.rs:92-184`，`:224-284`
- **Change**: 在 `modules/workspace-analyze/src/tree_diff.rs` 增加 `tree_diff_modified`，只扫描工作区并只读取 tracked 且 stamp 变化或缓存未命中的文件，返回 `TreeDiff::modified`，不计算 untracked、moves 与 likeness；`sync::plan` 用它替代整树 `tree_diff`。`sync_apply::apply` 在 `plan.is_some_and(|plan| plan.entries.is_empty())` 时跳过 `sync_index`；`indexed` 改为按需计算：仅在 `plan.is_none()` 且确实要移动内容时展开 store tree 内容，只有报告需要时读取 variant storage hash 列表。`modules/daemon/src/actions/sync_index.rs` 的 `ActionSyncIndexAll::process` 不再交换双方完整键表：在 `modules/vcs` 增加 `VCSIndex::summary()`（loose key 集合摘要加每个 pack 的 key 集合摘要）及按对端摘要选出本地缺失 pack/loose key 的方法；双方先交换摘要 blob，摘要相同直接 `reach_the_other_end` 返回，不同时只对摘要不同的 pack 与 loose key 构造方向过滤后的键列表并沿用现有 `carry_keys` 传输，去掉全并集的 `contains_keys` 与 `MissingObject` 全量检查。`cmd_sync::refresh_trees` 只打开一次 Workspace、Layout、Index、Store、copy、Sources 与 runtime，调用 `src/write/refresh.rs` 新增的批量入口 `refresh::refresh_many`；每个 tree 先读取 baseline structure 比较所有 position 的版本与 copy，全部相同则直接返回空报告，不执行 `tree.status` 全树扫描；存在不同 position 时才按需计算 `modified`，并复用同一个 runtime 与 copy。
- **Verify**: `cargo test -p rorolala-daemon --all-features`，`cargo test -p rorolala-vcs --all-features`，`cargo test -p librororala --all-features`，`cargo test -p rola --all-features`；新增测试覆盖：无 plan entries 的 sync 不快照 index、摘要相同不传输 key、只有单侧新增 pack 时只传该 pack 的键、down 后多个 tree 只打开一次资源、无 position 变化的 tree 不调用 `tree.status`；`tests/vcs-index-sync`、`tests/sync-chain`、`tests/daemon` 与 `tests/cli` 通过。
- **Status**: done 2026-12-16

### S10. `modules/layout` 与 `cmd_layout_entries`：按需打开 shard、流式 entries、自动 WAL compact（AD-011）

- **Files**: `modules/layout/src/layout.rs:161-200`，`:320-341`，`:544-555`，`:590-596`，`:796-828`；`modules/layout/src/log.rs:54-108`，`:173-236`；`modules/daemon/src/actions/layout_remote.rs:41-51`，`:218-258`；`app/cli/rola/src/layout/cmd_layout_entries.rs:242-315`
- **Change**: 把 `Shard.log` 改为可延迟打开：`Layout::open_in(dir, create=false)` 先读取目录中存在性，只打开有 snapshot 或非空 log 的 shard，把缺失或空 log 的 shard 保持为空任务；首次写入或刷新时按需创建或打开该 shard 的 `ShardLog`；如果 `dir` 中完全没有 Layout 文件，仍返回原来的 `NotFound`，保持 `Layout::open_existing` 对未解析副本的拒绝语义。`ShardLog::open_existing` 保留已有文件检查，不再为每个空 shard 打开两个句柄。把 daemon 的 `COMPACT_AT = 1024 * 1024`、`LOG_PER_SNAPSHOT = 1` 与 `compact_if_stale` 移入 `modules/layout` 的 `Layout::compact_if_stale`，并在 `Layout` 增加一次性的写后检查状态：`Layout::change` 或 `Batch::commit` 第一次成功写入时检查阈值并调用 `compact_if_stale`，只由写路径触发，读路径不触发；daemon 的 `local_layout` 改为调用同一方法；不新增 CLI 命令或配置项。`Layout` 增加逐条目访问 API，例如 `for_each_entry` 与 `entries_with_paths`，在 `cmd_layout_entries.rs` 先解析 `--id` 并在指定 `id` 时只调用 `layout.entry(id)` 与 `layout.path_of(id)`；不带 `id` 时按 shard 流式生成 `EntryItem` 并排序，不再先克隆 `layout.entries()`，`--json` 与普通输出共用同一份 `EntryItem` 列表。
- **Verify**: `cargo test -p rorolala-layout --all-features`，`cargo test -p rorolala-daemon --all-features`，`cargo test -p rorolala-workspace --all-features`，`cargo test -p rola --all-features`；新增测试覆盖空 Layout 与单条目 Layout 的 `open_existing`、延迟 shard 写入后可见、WAL 达到阈值时首次写入触发 compact、只读打开不触发 compact、`layout entries --json` 与 `--id` 输出保持不变；`tests/layout` 与 `tests/cli` 通过。
- **Status**: done 2026-12-16

### S11. `modules/tree` 与 `modules/status`：`content_keys` 与 `contents_of` 改用集合去重（AD-012）

- **Files**: `modules/tree/src/structure.rs:483-508`；`modules/status/src/existence.rs:234-280`
- **Change**: `TreeStructure::content_keys` 在用 `Vec<Key>` 保持返回顺序的同时维护 `HashSet<Key>` 做成员检查，description 与 entries 的顺序保持不变。`contents_of` 在递归合并 nested tree 内容键时维护同一个 `HashSet<Key>`，用 `set.insert(key)` 决定是否追加，避免每层 `keys.contains` 线性扫描；保持返回的键顺序与原实现一致，并对缺失 projection 的处理顺序不变。为大树和大量重复内容键增加规模测试，验证无重复且顺序稳定。
- **Verify**: `cargo test -p rorolala-tree --all-features`，`cargo test -p rorolala-status --all-features`
- **Status**: done 2026-12-16

## Verification

按受影响的 crate 逐步验证，最后再跑完整 gate：

- `cargo ci fmt` 与 `cargo ci fmt-check`
- `cargo ci i18n`，因为 `app/cli/rola/i18n/cmd_status.yml` 新增 `--no-cache` 文案
- `cargo test -p rorolala-workspace-analyze --all-features`
- `cargo test -p rorolala-status --all-features`
- `cargo test -p rorolala-tree --all-features`
- `cargo test -p rorolala-storage --all-features`
- `cargo test -p rorolala-vcs --all-features`
- `cargo test -p rorolala-layout --all-features`
- `cargo test -p rorolala-workspace --all-features`
- `cargo test -p rorolala-daemon --all-features`
- `cargo test -p librororala --all-features`
- `cargo test -p rola --all-features`
- `cargo ci clippy`
- `cargo ci doc`
- `cargo ci generated`，仅当内部公共 API 生成文件发生变化时运行
- `cargo ci integration-test`，重点观察 `tests/cli`、`tests/fetch-with`、`tests/tree`、`tests/layout`、`tests/sync-chain`、`tests/vcs-index-sync`、`tests/daemon`

没有 C# 与 C++ ABI 结构体改动，因此不运行 `dotnet-lint` 与 `dotnet-check`；没有改动 C ABI 符号，`tests/ffi-c` 与 `tests/ffi-cxx` 作为完整 gate 的一部分仅在最终 `cargo ci integration-test` 中确认。完成后可用 `.cache/e2e/audit-performance/` 下的同一批 fixture 复测 AD-001、AD-002、AD-003、AD-004、AD-005、AD-006、AD-007、AD-008 与 AD-009 的对应项，但复测数据不作为 gate。

## Out of scope

- Desktop、C#、C++ 调用方与 C ABI 结构体不新增字段，Mingling 命令注册不新增除 `--no-cache` 外的 flag。
- 不删除 `pack.rs::finish_pack` 的 `sync_all` 与目录同步，AD-008 的持久化取舍留给另行评审。
- 不新增 `layout compact` 命令或配置项，不改变 Vault daemon 现有压缩阈值以外的策略。
- 不修改 `modules/workspace-analyze/src/scan.rs::nested` 与 tree 扫描之间的跨模块重复目录遍历，避免在这轮引入 workspace-analyze 依赖 tree 的分层变化。
- 不改变网络协议的外部请求结构，`RolaDaemonSyncIndexAllRequest` 与现有 FFI 版本不变；只改变 daemon 内部 `sync-index-all` 的交换消息。
- 不评估协议线级带宽、不测冷缓存下的绝对毫秒数，不处理 Desktop 与 C# 性能路径。

## Revisions

| Date       | Base    | What changed                                                                                |
| ---------- | ------- | ------------------------------------------------------------------------------------------- |
| 2026-12-15 | 63e3062 | 初版：根据 `todo/audit-performance/AUDIT-2026-12-15-053208.md` 编写全部 12 条发现的修复步骤 |

## Open questions
