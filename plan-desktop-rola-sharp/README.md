---
base-commit: 239b7d9
date: 2026-12-15
work-on: wip/desktop-rola-sharp
---

# 把 Desktop 直接调用 `rola` 的位置迁入 RolaSharp

## Goal

按 `todo/audit-desktop-rola-calls` 的两份审计，把 `app/desktop` 中仍在启动 `rola` 的产品路径迁到 RolaSharp，并补上审计指出缺少的 RolaSharp 与 C ABI 接口。完成后，`RorolalaVCSPlugin` 不再启动 `rola`，树、Layout、所有权、同步、抓取、账户与密钥、文件操作都走 `librorolala` 的同一条写入或读取路径；`FileSystemPlugin` 为文件操作开放直接方法调用拓展点，Rorolala 插件通过它把 `fs-ops` 注册为方法调用，默认文件操作直接调用 RolaSharp。AD-002 到 AD-006 的无程序处理、错误文案、主题参数、启动器重复和无效声明一并处理，用户可配置的非 Rorolala 命令模板仍可启动自己的程序。

## Decisions

| Decision          | Value                                                                                                                                                                                                                                                                                                                                                                                          | Why                                                                       |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Scope             | AD-001、AD-007 到 AD-013 全部迁入；AD-002 到 AD-006 一并处理                                                                                                                                                                                                                                                                                                                                   | 这是用户选定的范围，审计表里的每个直接调用点都要有结论                    |
| C ABI             | 新增的导出与透明类型进入 C ABI，`ABI_VERSION` 从 10301 升到 10302                                                                                                                                                                                                                                                                                                                              | 导出或透明类型改变时 minor 增加；整个计划只在第一次新增导出时升一次       |
| 共享实现          | 命令行命令的核心逻辑移到 `librorolala`，CLI 保留参数、退出码和文案，调用库函数                                                                                                                                                                                                                                                                                                                 | 避免 Desktop 复制一套规则；命令行和 C ABI 必须给同一答案                  |
| 缺失接口          | 为 `rola layout ls`、`rola fetch --with`、账户与密钥、`rola fs-ops cp/mv/rm` 补 FFI、RolaSharp 封装，再迁调用点                                                                                                                                                                                                                                                                                | 审计 AD-007、AD-009、AD-010、AD-011 的接口空缺不在 Desktop 侧绕过         |
| 账户与密钥        | `rola_account_locate_at`、`rola_account_find_at`、`rola_key_paths_at`、`rola_account_select_at`、`rola_key_generate_at`；RolaSharp 增加 `AccountScope.List`、`AccountScope.Find(name, directory)` 与 `AccountWriter`                                                                                                                                                                           | 接受显式目录，不再依赖进程当前目录；密钥生成与当前账户写入从 CLI 层移入库 |
| Layout 列表       | `LayoutScope.List(directory)` 返回 `LayoutSummary(Name, Current, Tracking)`                                                                                                                                                                                                                                                                                                                    | `rola_layouts` 已有导出，只缺手写封装                                     |
| 抓取              | `WorkspaceWriter.Fetch(FetchRequest)` 包装 `rola_write_fetch`；`WorkspaceFetcher.Fetch` 组合 Layout、忽略规则和索引三步；`RolaWriteErrorKind.Transport` 保留传输失败                                                                                                                                                                                                                           | AD-009 的两个缺口分别补封装和组合；`VaultFetch` 需要继续识别不可达        |
| 文件操作          | `librorolala::fs_ops` 承接 CLI 的 fs-ops 核心，导出 `rola_fs_ops_cp/mv/rm`；RolaSharp 增加 `FileSystemWriter`，`Copy`、`Move`、`Remove` 每次带显式目录，失败抛 `RolaFsOpsError`                                                                                                                                                                                                                | AD-011 的 cp、mv、rm 要有完整写入接口，不能只覆盖 rm                      |
| FileSystem 拓展点 | `FileSystemPlugin` 新增直接方法调用拓展点 `IFileOperationMethod`：`Id`、`LabelKey` 与 `Copy`、`Move`、`RemoveDirectory`、`RemoveFile` 四个方法，返回失败原因或空；`FileOperationPresets.Add(IFileOperationMethod)` 把它的预置选项写入四个 `method:<Id>` 标记；`FileOps` 和 `Executor` 读到已注册标记时沿用现有冲突处理并直接调用方法，不解析占位符、不启动进程；模板预置和自定义模板仍走命令行 | 文件系统插件不需要认识 `rola` 或 `fs-ops` 文本，方法由提供它的插件实现    |
| Rorolala 文件操作 | `RorolalaOperations` 改为实现 `IFileOperationMethod`，用 `FileSystemWriter` 执行四个操作并把 `RolaFsOpsError` 的消息作为失败原因；`FileOperationPresets.Rorolala` 改为 `method:rorolala` 的四个默认值                                                                                                                                                                                          | `fs-ops` 以方法调用注册，默认预置不再依赖 `ROLA_EXE`                      |
| ROLA_EXE          | 从 Rorolala 插件的所有调用与 Git 插件的无效访问器移除；Rorolala 文件操作改为方法注册后也不使用它；`rola desktop` 仍设置这个变量供用户自定义模板使用                                                                                                                                                                                                                                            | AD-006 只删无效声明；自定义模板是用户写的程序，不纳入产品调用迁移         |
| 通知文案          | 所有权结果复用 CLI 的 held、missing 句子；空选择、缺少基目录使用下面列出的新键                                                                                                                                                                                                                                                                                                                 | 迁移后命令行的本地化文案不在 Desktop 路径上，必须由插件自己的目录提供     |
| 测试              | 每个库动作有 Rust 单测，每个新导出有 `tests/ffi-c` 模块或 RolaSharp 集成测试，每个 Desktop 入口由 desktop-host 套件覆盖                                                                                                                                                                                                                                                                        | 既要证明 C ABI 行为，也要证明 Desktop 不再走进程                          |
| Changelog         | 最终按 `changelog-entry` 分别记录 RolaSharp 与 FFI、Desktop 插件、FileSystem 方法调用拓展点的变更                                                                                                                                                                                                                                                                                              | 不让一次迁移只落在一个范围的条目里                                        |

## Steps

### S1. 为账户与密钥补库函数、FFI 和 RolaSharp 封装（AD-010）

- **Files**: `modules/auth/src/current.rs`, `modules/auth/src/keygen.rs`（新文件）, `modules/auth/src/lib.rs`, `modules/auth/src/locate.rs`, `app/cli/rola/src/account.rs`, `app/cli/rola/src/key/cmd_key_generate.rs`, `src/keys.rs`, `src/lib.rs`, `src/account_actions.rs`（新文件）, `utils/constants/src/lib.rs`, `modules/rola-sharp/AccountScope.cs`, `modules/rola-sharp/Write/AccountWriter.cs`（新文件）, `modules/rola-sharp/Write/RolaAccountError.cs`（新文件）, `modules/rola-sharp/Write/WriteResults.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/AccountActions.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/AccountsPanel.cs`, `tests/desktop-host/AccountsTests.cs`
- **Change**:
    - `auth::current` 增加可传路径的写入核心与 `set_account(name)`，返回写入路径；`ResCurrentAccount.write` 调用它并保留静默失败。`auth::keygen` 承接 `cmd_key_generate.rs` 的 `stem_of` 与 `generate`，错误类型保留名字缺失、找不到 `openssl`、生成失败、找不到密钥目录、安装目录创建失败五种。CLI 的 `key generate` 和 `account` 改用库函数，参数、退出码和文案不变。
    - `src/keys.rs` 增加按显式目录查找账户与密钥路径的函数：用 `Workspace::locate(directory)`、`Vault::locate(directory)`、`keys::roots` 和 `keys::scopes`，与 `rola account` 和 `rola key` 使用同一顺序。`src/account_actions.rs` 注册 `rola_account_locate_at`、`rola_account_find_at`、`rola_key_paths_at`、`rola_account_select_at`、`rola_key_generate_at`，并导出 `RolaKeyPaths`、`RolaKeyPair` 与 `RolaAccountError`（NotFound、NoUserDir、NameMissing、NoOpenSsl、KeyGen、InstallDir、Io）。把 `ABI_VERSION` 改成 10302。
    - `AccountScope` 增加 `List(string directory)`（返回按名称排序、去重的 `AccountListing(Name, Current)`，当前账户仍从 `UserScope.CurrentAccount` 读）与 `Find(string name, string directory)` 重载。新 `AccountWriter` 提供 `Select(directory, name)`、`Generate(name, install)`、`Paths(directory, secret)`；错误映射到新的 `RolaAccountError`。`UserScope` 的现有用户目录行为不变。
    - `AccountActions` 的 `List`、`Use`、`Create`、`Paths` 改调 RolaSharp，删除进程启动、JSON 解析与 `Program` 常量；`Named` 与 `Forbidden` 保留。`AccountsPanel` 不再用 `accounts.no_program` 作空消息兜底。
- **Verify**: `cargo fmt --all`, `cargo test -p rorolala-auth`, `cargo test -p librorolala keys`, `dotnet test tests/rola-sharp/RolaSharp.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~Account|FullyQualifiedName~Key"`, `dotnet test tests/desktop-host/PlinthHost.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~Accounts"`
- **Status**: pending

### S2. 封装 Layout 列表并迁 Layout、Vault、条目读取（AD-007）

- **Files**: `modules/rola-sharp/LayoutScope.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/LayoutEntriesCommand.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/UpstreamEntriesReading.cs`, `tests/rola-sharp/ScopeTests.cs`, `tests/desktop-host/UpstreamEntriesTests.cs`
- **Change**:
    - `LayoutScope` 增加 `public sealed record LayoutSummary(string Name, bool Current, string Tracking)` 和 `public static IReadOnlyList<LayoutSummary> List(string directory)`，调用 `rola_layouts`、`rola_layouts_count/at`、`rola_layout_name/is_current/tracking`，读到空句柄时抛 `RolaReadErrorKind.NoWorkspace`。
    - `LayoutEntriesCommand.Layouts` 改调 `LayoutScope.List`；`Local` 与 `Layout` 改调 `LocalLayoutScope`/`LayoutScope` 的 `Read` 和 `Entries`；`Vaults` 改读 `WorkspaceScope.Open(directory)`、`Read()` 后的 `Config.Vaults`。删除 `Arguments`、`Program`、`NoProgram`、`ParseEntries`、`ParseVaults`、`ParseLayouts` 与 `Sync.Coded` 的调用；保留调用方所需的 `Done`、`Said` 和列表记录，去掉不用的 `Code`。错误用 `RolaReadError` 的 kind 映射，`NoWorkspace` 与 `Unavailable` 仍说 `rorolala_vcs.not_a_workspace`。
    - `UpstreamEntriesReading.Vault` 的本地侧和 `Layout` 方法直接读 `LayoutScope`，不再经过 `LayoutEntriesCommand.Local/Layout`；转换 `RolaSharp.LayoutEntry` 时保留 Path、Uuid、Version、Owner、Description、Deprecated，忽略 Preference。
- **Verify**: `dotnet test tests/rola-sharp/RolaSharp.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~Layout"`, `dotnet test tests/desktop-host/PlinthHost.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~UpstreamEntries|FullyQualifiedName~LayoutRead"`
- **Status**: pending

### S3. 树操作与树描述迁到 TreeWriter（AD-001 的树部分、AD-012）

- **Files**: `app/desktop/Plugins/RorolalaVCSPlugin/TreePanelCommands.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/RorolalaTreeCreate.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/TreePanel.cs`, `tests/desktop-host/TreePanelTests.cs`, `tests/rola-sharp/WriteTests.cs`
- **Change**:
    - `TreePanelCommands.Stage`、两个 `StageAll` 重载、`Unstage`、`StageRemoval`、`StageRename` 打开 `WorkspaceScope.Open(tree)` 并 `Read`，用 `TreeWriter.Add/Remove/Reset` 执行；tree 路径作为 `target` 传给 writer，路径列表保持相对 tree 根的写法。失败用 `RolaWriteError` 经 `Sync.Told` 转换；删除 `Sync.Asked`、`Arguments`、`Batches`、`ArgumentBudget`、`Program` 与 `Run`。
    - `RorolalaTreeCreate.Make` 改调 `WorkspaceScope.Open(Path.GetDirectoryName(directory) ?? directory)` 和 `TreeWriter.Init(directory, force: true)`；没有 Workspace、权限或写入错误都用 `host.Log.Error` 记录转换后的消息，不再读取 `Sync.Program`。
    - `Description.Read` 改用 `TreeScope.MarkOf(tree)?.Description`，`Description.Staged` 用 `Mark.Described` 判断是否存在草稿；`Description.Write` 改用 `WorkspaceScope` 和 `TreeWriter.WriteDescription(text, tree)`，空白文本仍清除描述。删除直接操作 `.rola-tree/description` 的代码；`TreePanel` 的存在性检查改调新 helper。`TreePanelTests.TreeMark` 改成把 tree 放在一个已经 `rola init` 的 Workspace 里，使写入满足 `WorkspaceScope` 的前提。
- **Verify**: `dotnet test tests/rola-sharp/RolaSharp.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~A_tree"`, `dotnet test tests/desktop-host/PlinthHost.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~TreePanel|FullyQualifiedName~TreePanelTests"`
- **Status**: pending

### S4. 所有权与对齐按钮迁到 WorkspaceWriter 和 DaemonRequester（AD-001 align、AD-008）

- **Files**: `app/desktop/Plugins/RorolalaVCSPlugin/OverviewOperations.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/OwnershipActions.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/OwnershipCommand.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/UpstreamPlace.cs`, `modules/rola-sharp/WorkspaceScope.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/i18n/rorolala_vcs/strings.yml`, `tests/desktop-host/DraftFolderTests.cs`, `tests/desktop-host/OwnershipOpenTests.cs`, `tests/desktop-host/PlacesTests.cs`
- **Change**:
    - `OverviewOperations.Run` 的 align 与 ownership 分支删去 `Program` 与 `Ask`，改为打开 Workspace 并调用 writer：Rebuild、RestoreMove、RestoreContent、ConfirmRename、ConfirmLost、Connect 分别对应 `AlignMode.RestoreDelete`、`RestoreMove`、`RestoreModify`、`Rename`、`Delete`、`MoveTo(paired)`，请求通过 `AlignCommand.Request` 构造。TakeOwnership 调 `WorkspaceWriter.PlanOwnership`/`ApplyOwnership`，请求为 Hold + AllowPartial，refusal 的显示复用改为 internal 的 `OwnershipActions.Words`；`OwnershipActions.Change` 的进度参数改成可空的 `IProgressRun?` 并改为 internal，供没有进度卡的两个入口共用。取消合并分支的 `AlignMode.Delete` 改由 `WorkspaceWriter.Align` 完成，variant 文件移除和 `Cancel` 的进程路径留到 S7；本步保留 `CancelMerge` 分支原有的 `Program` 与 `Ask` 调用。所有错误经 `Sync.Told` 或 writer 结果同现有方式显示，仍调用 `host.Files.Touch` 与 `finished`。
    - `OwnershipCommand.Run` 打开 Workspace，用新 `WorkspaceScope.ResolveVault(string? name = null)` 读 `Config` 的默认或指定 Vault 得到 `VaultBinding`（没有可用 Vault 时抛 `RolaReadError` 的 `NotFound`），按 `UserScope.CurrentAccount` 用 `AccountScope.Find(name, directory)` 取账户，构造 `DaemonRequester` 调 `RequestOwnership`/`GiveupOwnership`。按 `DaemonOwnership` 的种类产生结果，遇到第一个 HeldBy 或 Missing 即停止；其句子用新插件键复用 CLI 文案，动作失败用 `RolaWriteError` 的消息。删除 `Arguments`、`Program` 与启动器路径。
    - `OwnershipActions` 的 `TargetEntries.Count == 0` 不再用 `ownership_unknown`，改用新 `ownership.empty`；删除不再使用的 `ownership_unknown`。`UpstreamPlace` 的 `no_program` 基目录检查改用 `place.no_directory` 与 `place.no_directory_why`。
    - 新增文案（同时写入 `strings.yml` 并运行 `check_symbols.py`）：`ownership.missing` 的 en 为 `The Vault holds no entry \`%{uuid}\``，zh-CN 为 `保险库中没有名为 \`%{uuid}\` 的条目`；`ownership.held`的 en 为`The entry \`%{uuid}\` is held by \`%{owner}\``，zh-CN 为 `条目 \`%{uuid}\` 由 \`%{owner}\` 持有`；`ownership.empty`的 en 为`No entry was chosen`，zh-CN 为 `未选择任何条目`；`place.no_directory`的 en 为`Nothing was done`，zh-CN 为 `没有执行任何操作`；`place.no_directory_why`的 en 为`No folder is open here, so the work was not touched`，zh-CN 为 `这里没有打开的文件夹，因此没有改动工作`。
- **Verify**: `dotnet test tests/desktop-host/PlinthHost.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~DraftFolder|FullyQualifiedName~OwnershipOpen|FullyQualifiedName~Places"`, `cargo ci i18n`
- **Status**: pending

### S5. 抓取迁到 RolaSharp（AD-009、AD-002）

- **Files**: `modules/rola-sharp/Write/WriteRequests.cs`, `modules/rola-sharp/Write/WorkspaceWorkflows.cs`, `modules/rola-sharp/Write/WorkflowResults.cs`, `modules/rola-sharp/Write/WorkspaceFetcher.cs`（新文件）, `modules/rola-sharp/Write/RolaWriteError.cs`, `modules/rola-sharp/Write/WriteResults.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/Fetch.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/BlobFetch.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/VaultFetch.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/VersionGraphView.Actions.cs`, `tests/desktop-host/FetchTests.cs`, `tests/desktop-host/BlobFetchTests.cs`, `tests/rola-sharp/WriteTests.cs`
- **Change**:
    - `WriteRequests.cs` 加 `FetchRequest : WriteRequest`，字段 `Words`、`Recursive`；`WorkspaceWorkflows.cs` 加 `WorkspaceWriter.Fetch(FetchRequest, Progress?, Cancellation?)`；新结果记录 `FetchEntry(Target, Path, Version)`、`FetchSource(Vault, Count)`、`FetchResult(Entries, Sources)` 放 `WorkflowResults.cs`。`WriteResults` 的 `Action` 读取 `RolaActionErrorTag`，Transport 映射为新 `RolaWriteErrorKind.Transport`；其他保持 `Action`。
    - 新 `WorkspaceFetcher` 持有 `WorkspaceScope`，用 S4 的 `WorkspaceScope.ResolveVault` 取目标，用 `UserScope.CurrentAccount` 与 `AccountScope.Find(name, directory)` 取账户，再构造 `DaemonRequester` 依次调用 `FetchLayout`、`FetchIgnoreRules`、`SyncIndexAll(Down)`；返回 `FetchLayoutResult(Name, LayoutPath)`。
    - `Fetch.Run(directory)` 改调 `WorkspaceFetcher.Fetch`，返回 `(bool Done, string Said, RolaWriteErrorKind? Kind)`；删除 `Arguments`、`Transport`、`Sync.Coded`。`VaultFetch` 删除 `Program` 检查（AD-002 的静默分支随之消失），按 `RolaWriteErrorKind.Transport` 更新 `Reach`；`FetchTests` 相应更新。
    - `BlobFetch.Run(directory, variant, recursive)` 改调 `WorkspaceWriter.Fetch`，先由 `ResolveVault` 决定 `WriteTarget.Named`，删除 `Arguments`、`Sync.Asked` 和 program 参数；`VersionGraphView.Actions.BeginFetchBlobs` 删除 program 检查与 `ownership_unknown` 分支，保留离线判断。
- **Verify**: `dotnet test tests/rola-sharp/RolaSharp.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~Fetch"`, `dotnet test tests/desktop-host/PlinthHost.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~Fetch|FullyQualifiedName~BlobFetch"`
- **Status**: pending

### S6. 把 fs-ops 核心移入库并导出 C ABI、RolaSharp（AD-011 的接口部分）

- **Files**: `src/fs_ops.rs`（新文件，或 `src/fs_ops/` 模块）, `src/lib.rs`, `app/cli/rola/src/cmd_fs_ops.rs`, `app/cli/rola/src/cmd_fs_ops/cp.rs`, `app/cli/rola/src/cmd_fs_ops/mv.rs`, `app/cli/rola/src/cmd_fs_ops/rm.rs`, `app/cli/rola/src/cmd_fs_ops/git_rola.rs`, `modules/rola-sharp/Write/FileSystemWriter.cs`（新文件）, `modules/rola-sharp/Write/WriteResults.cs`, `tests/rola-sharp/WriteTests.cs`
- **Change**:
    - 把 `cmd_fs_ops.rs` 与三个 handler 中的核心路径操作、Layout 与 tree 暂存、git-rola 记录处理移入 `librorolala::fs_ops`，提供带显式 `cwd` 与 `from/to` 的 `copy`、`move`、`remove` 请求与结果，错误携带 CLI 已有的 `FsOpsBlock` 种类与失败原因。CLI 的 handler 只保留参数解析、退出码与文案，调用库函数；`cmd_fs_ops.rs` 的共享 helper 只剩 CLI 专属部分。
    - 新增导出 `rola_fs_ops_cp`、`rola_fs_ops_mv`、`rola_fs_ops_rm`，输入 `RolaFsOpsRequest`（含 `cwd`、`from`、`to`、`allow_destroy_workspace`、`keep_uuid`），结果与 `RolaFsOpsError` 带 block 种类、路径和原因；错误类型与 `WriteError` 分开，避免把文件操作拒绝混入未跟踪或布局错误。RolaSharp 新增 `FileSystemWriter`，`Copy(directory, from, to)`、`Move(directory, from, to)`、`Remove(directory, from)` 每次带显式目录并包装三个导出，失败抛 `RolaFsOpsError`（`Kind`、`Path`、`Reason`，消息供 Desktop 显示）；`FileSystemResult(From, To)` 对应成功结果。
- **Verify**: `cargo test -p librorolala fs_ops`, `cargo test -p librorolala cmd_fs_ops`（若 CLI 单测仍在 CLI crate，则运行 `cargo test -p rola fs_ops`）, `dotnet test tests/rola-sharp/RolaSharp.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~FileSystem"`
- **Status**: pending

### S7. 为 FileSystem 开放方法调用拓展点并迁移 fs-ops 调用（AD-011、AD-004）

- **Files**: `app/desktop/Plugins/RorolalaVCSPlugin/AlignCommand.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/OverviewOperations.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/RorolalaOperations.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/RorolalaVCSPlugin.cs`, `app/desktop/Plugins/FileSystemPlugin/Presets.cs`, `app/desktop/Plugins/FileSystemPlugin/FileOps.cs`, `app/desktop/Plugins/FileSystemPlugin/Executor.cs`, `app/desktop/Plugins/FileSystemPlugin/FileSystemPlugin.cs`, `tests/desktop-host/CommandTests.cs`, `tests/desktop-host/ConfigurationTests.cs`
- **Change**:
    - `AlignCommand.Remove` 改调 `FileSystemWriter.Remove(directory, variant)`，删除 `Sync.Program` 检查与构造进程参数的代码；`OverviewOperations.Cancel` 的 variant 文件移除同样调用它，并删掉 S4 留下的 `Program` 与 `Ask` 路径。合并结束的 `AlignMode.Delete` 仍由 `WorkspaceWriter.Align` 完成；两个入口失败时用 `RolaFsOpsError` 的消息显示。
    - `Presets.cs` 增加公开接口 `IFileOperationMethod`，含 `Id`、`LabelKey` 与四个方法 `string? Copy(string from, string to)`、`string? Move(string from, string to)`、`string? RemoveDirectory(string from)`、`string? RemoveFile(string from)`，返回 `null` 表示完成，非空是给用户看的失败原因。`FileOperationPresets` 增加方法注册表，`BuiltIn()` 一并清空；新增 `MethodToken(string id)` 返回 `method:<id>`，`Add(IFileOperationMethod method)` 按 `Id` 去重并加入写入四个方法标记的预置选项（放在 custom 之前），`TryMethod(string command, out IFileOperationMethod? method)` 按完整标记查找。`FileOperationPresets` 增加 `RorolalaId` 常量 `rorolala`，`FileOperationPresets.Rorolala` 的四个值改为 `MethodToken(RorolalaId)`，使 `FileOps.DefaultCopy` 等默认值与注册选项保持同一文本；`IFileOperationPreset` 和模板预置继续给 Windows、Unix 和贡献模板的插件使用。
    - `Executor.cs`：`Validate` 对以 `method:` 开头的值检查是否注册，未注册时返回 ``the command `<value>` names no file operation method``，已注册时不再要求占位符或环境变量；模板校验不变。`Run` 增加方法调用路径：按 `Operation` 选择 `Copy`、`Move`（`Move` 与 `Rename`）、`RemoveDirectory` 或 `RemoveFile`，沿用现有的取消、问题、冲突、跳过、原地复制与替换、改名处理，把解析后的 `from` 与 `to` 交给方法，不再展开模板或启动进程；非空返回值或抛出的异常成为该项的失败原因，其余项继续运行。
    - `FileOps.cs`：`Ask` 经 `TryMethod` 分流，方法路径调用 `Executor` 的新重载，模板路径保留 `Executor.Run(plan, command)`；`CommandFailed` 接收失败原因字符串列表，`Ask` 把 `result.Failure?.Note ?? result.Note` 收集起来，进程和方法的失败共用同一张 `rorolala_file_system.command_failed` 通知卡；`failed` 回调仍按现有方式调用。更新 `FileOps` 的文档注释，说明操作可以由本程序的方法完成，也可以由命令模板完成。
    - `RorolalaOperations.cs` 改为实现 `IFileOperationMethod`：`Id` 为 `FileOperationPresets.RorolalaId`，`LabelKey` 仍为 `rorolala_vcs.setting.preset`，删除 `Commands`；四个方法以 `Environment.CurrentDirectory` 作为目录调用 `FileSystemWriter.Copy`、`FileSystemWriter.Move`、`FileSystemWriter.Remove`，`RemoveDirectory` 与 `RemoveFile` 都调 `Remove`，捕获 `RolaFsOpsError` 并返回其消息，成功返回 `null`。`RorolalaVCSPlugin.cs` 的注释按方法注册更新，`FileOperationPresets.Add(new RorolalaOperations())` 保持调用；`FileSystemPlugin` 不增加 RolaSharp 项目引用，也不含 `rola` 命令文本。
    - `ConfigurationTests` 的默认预置断言改按方法标记核对，并补充注册假 `IFileOperationMethod` 后预置读回为对应选项的检查；`CommandTests` 补充方法标记通过 `Validate`、未注册的方法标记被拒、`Executor.Run` 直接调用方法并处理 Replace 与 Rename、方法失败返回原因且其余项继续的检查。AD-004 的 `tree init` 与 fs-ops 缺少 `--theme-choice=desktop-friendly` 随对应进程路径一起消失。
- **Verify**: `dotnet test tests/desktop-host/PlinthHost.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~Configuration|FullyQualifiedName~Command|FullyQualifiedName~Align"`, `cargo ci dotnet-lint`
- **Status**: pending

### S8. 删除 Bring 的旧命令行路径（AD-013）

- **Files**: `app/desktop/Plugins/RorolalaVCSPlugin/BringCommand.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/BringFlow.cs`, `tests/desktop-host/UpstreamEntriesTests.cs`
- **Change**:
    - 删除 `BringCommand.Run`、`Arguments`、`Parse`、`BringAnswer`、`BringLanded`、`Failed`、`Text` 与 JSON 解析；保留 `Reference(LayoutEntry)`、`Reference(UpstreamCarry)` 和 `PatternCharacters`，因为 `BringFlow` 还在用它们。更新类文档为只提供引用拼写，不执行命令。
    - `BringFlow` 删除 `Program()`、`RefuseNoProgram()` 以及 `Start` 的 `Program() is null` 前置检查；WorkspaceWriter 路径保持不变。`UpstreamEntriesTests` 删除 `BringCommand.Arguments` 与 `BringCommand.Parse` 的旧测试，保留 `Reference` 测试。
- **Verify**: `dotnet test tests/desktop-host/PlinthHost.IntegrationTests.csproj -c Release --no-restore --filter "FullyQualifiedName~UpstreamEntries|FullyQualifiedName~Bring"`
- **Status**: pending

### S9. 删除命令行启动器与 ROLA_EXE 产品依赖（AD-002 到 AD-006）

- **Files**: `app/desktop/Plugins/RorolalaVCSPlugin/CommandLine.cs`（删除）, `app/desktop/Plugins/RorolalaVCSPlugin/FailureReport.cs`（删除）, `app/desktop/Plugins/RorolalaVCSPlugin/Sync.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/AccountActions.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/OverviewOperations.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/LayoutEntriesCommand.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/TreePanelCommands.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/OwnershipCommand.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/AlignCommand.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/Fetch.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/BlobFetch.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/VaultFetch.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/VersionGraphView.Actions.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/RorolalaTreeCreate.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/BringFlow.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/UpstreamPlace.cs`, `app/desktop/Plugins/RorolalaVCSPlugin/i18n/rorolala_vcs/strings.yml`, `app/desktop/Plugins/GitVCSPlugin/GitRolaCommandLine.cs`, `app/desktop/Plugins/GitVCSPlugin/GitRolaActions.cs`
- **Change**:
    - 删除 `CommandLine`、`FailureReport`、`Sync.Asked`、`Sync.Coded`、`Sync.Theme`、`Sync.Program`、`Sync.FailedToRun`，以及所有已无调用的 `Arguments`、`Program`、`Theme` 常量、`ProcessStartInfo` 路径；`OverviewOperations.Ask`、`AccountActions.Run`、`LayoutEntriesCommand.Read`、`TreePanelCommands.Run` 在对应步骤迁完后全部删除。确认 `RorolalaVCSPlugin` 中不再有 `Process.Start` 启动 `rola` 的路径。
    - `GitRolaCommandLine` 的说明删掉 `rola fs-ops`，只保留 `git-rola`；删除 `GitRolaPrograms.RolaVariable` 与 `GitRolaPrograms.Rola`（AD-006）。Git 插件其他调用保持。
    - 删除不再被引用的 `rorolala_vcs.sync.no_program`、`rorolala_vcs.accounts.no_program`、`rorolala_vcs.ownership_unknown`、`rorolala_vcs.place.no_program` 与 `no_program_why`；保留 `rola desktop` 设置 `ROLA_EXE` 的环境变量代码，因为用户自定义的 FileSystem 模板仍可按它启动程序。
    - 检查所有 `ROLA_EXE` 引用，产品代码只允许 `rola desktop` 的设置点和 FileSystem 自定义模板的执行环境；`VaultFetch` 的无程序静默、`OverviewOperations` 与 `VersionGraphView.Actions` 的 `ownership_unknown`、`RorolalaTreeCreate` 的主题参数问题都随本步关闭。
- **Verify**: `cargo ci dotnet-lint`, `git grep -n -e "ROLA_EXE" -e "Process.Start" -- app/desktop/Plugins/RorolalaVCSPlugin`（结果只剩自定义进程路径或为空）, `cargo ci i18n`, `dotnet test tests/desktop-host/PlinthHost.IntegrationTests.csproj -c Release --no-restore`
- **Status**: pending

### S10. 补齐测试、文案检查和交接产物

- **Files**: `tests/ffi-c/ffi-account/test.c`（新模块，覆盖账户列表、查找、密钥路径和选择）、`tests/ffi-c/ffi-fs-ops/test.c`（新模块，覆盖 cp、mv、rm 的拒绝与结果）、`tests/rola-sharp/ScopeTests.cs`, `tests/rola-sharp/WriteTests.cs`, `tests/desktop-host/UpstreamEntriesTests.cs`, `tests/desktop-host/AccountsTests.cs`, `tests/desktop-host/FetchTests.cs`, `tests/desktop-host/BlobFetchTests.cs`, `tests/desktop-host/TreePanelTests.cs`, `tests/desktop-host/CommandTests.cs`, `tests/desktop-host/ConfigurationTests.cs`, `dev/CHANGELOG-DETAILS.md`, `CHANGELOG.md`, `build/`
- **Change**:
    - 新 C ABI 模块用临时 Workspace 和用户目录环境构造账户与文件操作夹具，检查成功与失败两种答案；Rust 单测覆盖目录解析、账户选择写入、密钥生成失败、fs-ops block 种类。RolaSharp 测试覆盖 `LayoutScope.List`、`AccountScope.List/Find`、`AccountWriter`、`WorkspaceWriter.Fetch`、`WorkspaceFetcher`、`FileSystemWriter`。desktop-host 测试覆盖每个迁移入口的成功、失败和无 Workspace 路径，以及 `IFileOperationMethod` 注册、方法标记校验和方法直接调用，并断言 Rorolala 预置不启动进程。
    - 所有新增或改写的用户文案运行 `.agents/skills/write-documents/scripts/check_symbols.py`；`cargo ci i18n` 与 `dotnet-lint` 必须通过。
    - 按 `changelog-entry` 写条目：RolaSharp 与 C ABI 的账户、Layout 列表、fetch、fs-ops 导出（含 ABI 10302），Desktop 插件迁入 RolaSharp 与低严重度项清理，FileSystem 的方法调用拓展点与 Rorolala 方法注册；不要手改自动编号，按工具生成顺序提交。运行 `cargo dev export-lib`、`cargo dev export-desktop`、`cargo dev export-desktop-plugin`，让 `build/lib`、`build/bin/desktop` 与插件目录带新 ABI 与插件。
    - 运行 `cargo fmt --all`、`cargo ci fmt-check`、`cargo ci test`、`cargo ci clippy`、`cargo ci doc`、`cargo ci generated`、`cargo ci cpp-header`、`cargo ci integration-test`、`cargo ci dotnet-lint`、`cargo ci dotnet-check`；最后运行 `python dev/clean-up/clean-up-worktree.py`，删除所有临时 `__` 文件。
- **Verify**: 上述 gate 全部退出码为 0；`git grep -n "ROLA_EXE" -- app/desktop/Plugins/RorolalaVCSPlugin` 无结果；`tests/ffi-c` 的套件在非 Windows 主机上运行通过；`build/lib/rorolala.h` 的 ABI 版本为 10302 且包含新导出。
- **Status**: pending

## Verification

按依赖顺序完成 S1 到 S10。每一步先跑该步的定向测试；Rust 侧改动先 `cargo fmt --all`，C# 侧改动先 `cargo ci dotnet-lint`。最后运行 `cargo ci integration-test`（包含 Rust 集成套件与 `.NET` 套件）、`cargo ci generated`、`cargo ci cpp-header`、`cargo ci doc`、`cargo ci dotnet-check`。没有新增 CLI 命令或退出码，因此 `cargo ci i18n` 只需检查新增的桌面插件键；C ABI 头文件的静态断言和 C 测试模块由 `tests/ffi-c` 编译链核对。完成后再导出 `build/`。

## Out of scope

用户自己在 FileSystem 设置中写出的命令模板仍会启动用户指定的程序，包括用户自己写的 `rola` 命令；这不属于审计盘点出的产品调用点。`git-rola` 与 `git` 的调用、终端插件里用户输入的命令、`THIRD_PARTY/PlinthHost` 框架代码保持现状。`rola desktop` 继续向进程设置 `ROLA_EXE`，因为用户模板可能读取它。

## Revisions

| Date       | Base    | What changed                                                                                                            |
| ---------- | ------- | ----------------------------------------------------------------------------------------------------------------------- |
| 2026-12-15 | c7e49c4 | 初稿；按用户选择覆盖全部审计调用点和 AD-002 到 AD-006                                                                   |
| 2026-12-17 | 239b7d9 | fs-ops 改为 FileSystem 的直接方法调用拓展点，Rorolala 以方法注册并调用 RolaSharp `FileSystemWriter`；基线更新到 239b7d9 |

## Open questions
