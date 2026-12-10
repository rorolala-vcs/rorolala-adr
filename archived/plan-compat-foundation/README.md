---
base-commit: 3962068e
date: 2026-11-30
work-on: wip/compat-foundation
---

# `0.5` 兼容基础设施：能力协商与版本门

状态：正稿。十条 Open questions 已由用户裁定并写入 Decisions，2026-12-01 依 `3962068e` 修订。本轮只铺路，不实现旧数据迁移，也不恢复旧树读取。

草稿来源：`todo/plan-merkle-tree/RAW_README_IF_NOT_COMPATIBLE.md:211-283`。

## Goal

给 rola-daemon 增加能力协商与 action 降级：同一个 API 可以有多个 action id，客户端与 Vault 先协商选定一个再通信。后续 action 的变化不改旧 action，只新增 action。action 上限按用户裁定收窄到 u16，请求与确认的宽度一起改。

给 rola 的不可变层设置版本号：存储模型版本 1，覆盖 tree、storage 与 vcs-index，任一层变化就提升；布局模型版本 1。`rola support` 打印 lib 与 cli 支持的协议 action 列表、最大存储版本、布局版本，以及找到的 Workspace 或 Vault 的版本与是否受支持。版本列表采用只增模型，表示本构建支持的最大版本，向下兼容。

本轮只铺路，不实现旧数据迁移，也不恢复旧树读取。

## Current state

动工前先认清现状，避免把版本号加到错误的位置。

- `Action::ID` 与 `wire::Request.id` 都是 `u32`（`modules/protocol/src/action.rs:26-56`，`modules/daemon/src/wire.rs:26-40`）。确认回执只回 `[u8;2]`，注释明确说它假设 id 保持很小（`modules/daemon/src/wire.rs:42-52`）。注册表是一个按 id 排的 `Vec`，空槽保留（`modules/daemon/src/registry.rs:62-99`）。
- 现有 action 的 id 是 `0` 到 `20`，其中 `20` 是 `sync-tree`；下一个空号是 `21`。
- 现在没有能力协商。`ActionHandshake` 只交换问候语，没有版本或 action 列表（`modules/daemon/src/actions/handshake.rs:28-70`）。
- `FRAME_VERSION = 1` 与 `PACK_INDEX_VERSION = 2` 是编码版本，不是存储模型版本（`modules/storage/src/frame.rs:7`，`modules/storage/src/pack.rs:14`）。`StorageConfig` 只有 `[storage]` 与 `[workspaces]`/`[vaults]`，没有版本字段（`modules/storage/src/config.rs:21-40`）；`rolast.toml` 由 `toml_edit` 读改写（`modules/storage/src/protocols/rorolala/config.rs`）。
- Layout 快照已经有自己的编码版本 `VERSION = 3` 与 `LEGACY_VERSION = 2`（`modules/layout/src/snapshot.rs:25-35`）。用户要求的「layout 版本 1」是一个独立的模型版本，不是把快照编码版本改回 1。Layout 是一个由 `log-*.wal` 与 `snap-*.bin` 组成的目录（`modules/layout/src/layout.rs:45-60`），没有配置或标记文件。
- `rola support` 不存在，`app/cli/rola/src` 下没有这个命令；`app/cli/rola/src/cmd_version.rs` 是同类只读命令的样板。
- `PackKind` 现在有 `Object`、`Manifest`、`TreeIndex`（`modules/storage/src/protocols/rorolala/consts.rs`）；存储模型版本 1 要把它算进去。
- 退出码已经用到 `255`（`app/cli/rola/src/exit_codes.rs`），没有空号；`EC_ERR_DOCS_ARGUMENT = 255` 与通用块的 `EC_ERR_UNMATCHED = 14` 重复。
- 命令结果的 stdout 一律经 `t!` 走 `app/cli/rola/i18n/`；`rola support` 的文案同样如此。

## Decisions

| 决策             | 值                                                                                                 | 依据       |
| ---------------- | -------------------------------------------------------------------------------------------------- | ---------- |
| 能力协商         | 从此版本开始，daemon 与 lib 都支持 action 选择与降级                                               | 用户补充   |
| API 与 action    | 同一 API 可有多个 action id，先协商再通信                                                          | 用户补充   |
| 后续 action 变化 | 不改旧 action，只新增 action                                                                       | 用户补充   |
| action 上限      | u16，请求与确认都收窄到 u16，超过上限的 id 在构建期与运行期都拒绝                                  | OQ-1 选 B  |
| 协商承载         | 新增 `capabilities` action，ID `21`，API 名 `capabilities`，版本 1                                 | OQ-2 选 B  |
| API 元数据       | 每个 action 声明 `API` 与 `VERSION`，build script 生成 `API -> [id]` 表                            | OQ-3 选 A  |
| 存储模型版本     | 版本 1，写进 `rolast.toml` 顶层 `version`，覆盖 tree、storage、vcs-index                           | OQ-4 选 A  |
| 布局模型版本     | 版本 1，独立于快照编码版本 3，写在 Layout 目录的 `model-version` 文件                              | OQ-5 选 A  |
| 版本列表         | 只增模型，表示本构建支持的最大版本，向下兼容                                                       | 用户补充   |
| `rola support`   | 只打印编译期能力与本地找到的 Workspace 或 Vault 版本，不连 daemon                                  | OQ-6 选 A  |
| 迁移命令         | 只给提示，不加 `rola migrate` 空壳                                                                 | OQ-7 选 A  |
| 版本与变更记录   | `0.5.0`，`feature`，线格式变则 `breaking: true`                                                    | OQ-8 选 A  |
| C ABI 暴露       | 本轮只在 CLI 与 Rust lib 暴露版本                                                                  | OQ-9 选 A  |
| 旧客户端         | 不支持混合版本，遇到即拒绝                                                                         | OQ-10 选 C |
| 旧数据           | 本轮不迁移，不恢复旧树读取                                                                         | 用户补充   |
| 退出码           | 退役 `EC_ERR_DOCS_ARGUMENT = 255`，新增 `EC_ERR_INCOMPATIBLE_VERSION = 255`                        | 用户裁定   |
| 版本门的落点     | `Workspace::storage_set`、`Vault::storage_set`、`for_directory`、`Layout::open` 拒绝；写入口写版本 | 用户裁定   |

`rola support` 的输出，字段与顺序按用户确认的形状：

```text
ROLA_PROTOCOL:
  0000  handshake
  0001  sync-all
  0002  sync-index-all
  ...

STORAGE_MAX_VERSION: 1
LAYOUT_MAX_VERSION: 1

WORKSPACE: <path>
  STORAGE_VERSION: 1, supported
  LAYOUT_VERSION: 1, supported
```

找到 Vault 时用 `VAULT:` 一行加同样两行。版本更高时：

```text
  STORAGE_VERSION: 2, unsupported, this build supports up to 1
HINT: update rola to a build that supports this storage version
```

不出现 `rola migrate`。`ROLA_PROTOCOL:`、`STORAGE_MAX_VERSION:`、`LAYOUT_MAX_VERSION:`、`WORKSPACE:`、`VAULT:`、`HINT:` 与 action 名不翻译；`supported`、`unsupported`、`this build supports up to N` 与提示句在 `en` 与 `zh-CN` 各写一份。

## Steps

执行顺序：S1 → S2 → S4 → S3 → S5 → S6 → S7 → S8 → S9 → S10。S3 的 `proc_action_by` 用 `u16`，所以它在 S4 之后。

### S1 审计 action id 与线格式

- **文件**：`modules/protocol/src/action.rs`，`modules/daemon/src/wire.rs`，`modules/daemon/src/registry.rs`，`modules/daemon/src/begin.rs`，`modules/daemon/build.rs`，`modules/daemon/tmpl/registry.tmpl`，`modules/daemon/src/actions/handshake.rs`，新建 `todo/plan-compat-foundation/ACTION-MATRIX.md`
- **改动**：把现状写成清单：每个 action 的 id 与包含它的文件、`Action::ID`/`get_id`/`wire::Request.id`/`confirmation`/`read_confirmation` 的类型与字节宽度、注册表槽位与空槽规则、`begin.rs` 如何用 `request.id` 查表、握手能带什么。清单末尾写结论：请求与确认收窄到 `u16`，id 上限 `65535`，`UnknownAction` 携带 `u16`。清单只陈述现状与结论，不改代码。
- **验证**：人工复核清单与 `git grep -n 'get_id\|confirmation(\|UnknownAction\|request.id'` 的结果一致
- **状态**：done 2026-12-01

### S2 为 action 增加 API 与版本元数据

- **文件**：`modules/protocol/src/action.rs`，`modules/daemon/build.rs`，`modules/daemon/tmpl/registry.tmpl`，`modules/daemon/src/actions/` 下每个 action 文件
- **改动**：`Action` 增加 `const API: &'static str` 与 `const VERSION: u16 = 1`，`ID` 的类型不动（S4 再收窄）。每个现有 action 写自己的 API 名，名字就是它现在被调用的名字（`handshake`、`sync-all`、`sync-hashes`、`sync-tree` 等），版本 `1`。`build.rs` 在解析 `impl Action` 时读出 `API` 与 `VERSION`，生成 `pub const APIS: &[(&str, u16, u16)]`（API、版本、id）并放进 `registry.rs`；同一个 `(API, VERSION)` 出现两次时构建失败。`ensure_unique_ids` 不变，另加 `ensure_unique_api_versions`。
- **验证**：`cargo test -p rorolala-daemon registry`，两个 action 声明同一 `(API, VERSION)` 时构建失败
- **状态**：done 2026-12-01

### S3 增加能力协商与 action 选择

- **文件**：新建 `modules/protocol/src/capability.rs`，`modules/protocol/src/lib.rs`，`modules/protocol/src/error.rs`，新建 `modules/daemon/src/actions/capabilities.rs`，`modules/daemon/src/action.rs`
- **改动**：`capability.rs` 定义 `Supported { protocol: u16, apis: BTreeMap<String, Vec<u16>> }`、`Chosen { protocol: u16, apis: BTreeMap<String, u16> }` 与纯函数 `select(ours: &Supported, theirs: &Supported) -> Result<Chosen, ActionError>`：协议版本取两者支持上限的较小值，某个 API 在两侧都出现时取不超过该上限的最高版本，一个共同版本都没有时返回 `ActionError::NoCommonVersion { ours, theirs }`。`capabilities` action 的 ID 是 `21`、API 名 `capabilities`、版本 `1`、`Input = ()`、`Output = Chosen`：Workspace 用 `only_workspace` 交出自己由 `APIS` 构造的 `Supported`，Vault 以 `OnlyVault` 回答自己的，两边调用同一个 `select` 得到同一张表，Workspace 把它作为输出。`action.rs` 增加 `proc_action_by<A>(..., id: u16)`，`proc_action` 继续用 `A::ID`；本轮不改现有调用方，选择结果由 `capabilities` 的调用方持有并传给 `proc_action_by`。
- **验证**：`cargo test -p rorolala-daemon negotiation`，`cargo test -p rorolala-protocol capability`；一个新旧 id 并存的假服务器能选中旧 id，无共同版本时返回 `NoCommonVersion`
- **状态**：done 2026-12-01
- **依赖**：S4

### S4 把 action 上限改为 u16

- **文件**：`modules/protocol/src/action.rs`，`modules/protocol/src/error.rs`，`modules/daemon/src/wire.rs`，`modules/daemon/src/registry.rs`，`modules/daemon/src/begin.rs`，`modules/daemon/src/action.rs`，`modules/daemon/build.rs`
- **改动**：`Action::ID` 与 `get_id` 改为 `u16`；`wire::Request.id` 改为 `u16`，`confirmation(id: u16) -> [u8;2]` 与其读取保持两字节大端，`read_confirmation` 与比较一起改；`do_action_with` 与 `begin.rs` 的调用改为 `u16`；`ActionError::UnknownAction(u16)`；`build.rs` 的 id 解析改为 `u16`，超过 `65535` 的 id 让构建失败。
- **验证**：`cargo test -p rorolala-daemon wire`，边界 id `0` 与 `65535` 的编解码，`65536` 不在 `u16` 之内
- **状态**：done 2026-12-01

### S5 增加存储模型版本 1

- **文件**：新建 `modules/storage/src/version.rs`，`modules/storage/src/lib.rs`，`modules/storage/src/config.rs`，`modules/storage/src/error.rs`，`modules/storage/src/protocols/rorolala/config.rs`，`modules/storage/src/protocols/rorolala.rs`，`modules/workspace/src/lib.rs`，`modules/vault/src/lib.rs`，`src/storage_set.rs`
- **改动**：`version.rs` 定义 `STORAGE_MODEL_VERSION: u16 = 1`、`FIRST_STORAGE_MODEL_VERSION: u16 = 1` 与 `accept(found: u16) -> Result<(), ModelTooNew>`。`StorageConfig` 增加顶层 `version: Option<u16>` 与 `model_version()`，缺省按 `1` 读。`RorolalaStorage::create` 在 `rolast.toml` 没有 `version` 时写入 `version = 1`（`toml_edit`）。`StorageConfigError` 增加 `VersionTooNew { path: PathBuf, found: u16, max: u16 }`。`Workspace::storage_set`、`Vault::storage_set` 与 `crate::storage_set::for_directory` 在交出 `StorageSet` 之前逐 store 读 `rolast.toml` 的版本，高于 `STORAGE_MODEL_VERSION` 时返回 `VersionTooNew`。
- **验证**：`cargo test -p rorolala-storage version`，`cargo test -p rorolala-workspace -p rorolala-vault`
- **状态**：done 2026-12-01

### S6 增加布局模型版本 1

- **文件**：`modules/layout/src/lib.rs`，`modules/layout/src/layout.rs`，`modules/layout/src/error.rs`
- **改动**：`lib.rs` 导出 `LAYOUT_MODEL_VERSION: u16 = 1` 与 `FIRST_LAYOUT_MODEL_VERSION: u16 = 1`；`layout.rs` 用常量 `MODEL_VERSION_FILE = "model-version"` 命名 Layout 目录下的标记文件，`Layout::create` 写入当前模型版本，`Layout::open` 与 `open_existing` 读取它，缺省按 `1` 读，高于 `LAYOUT_MODEL_VERSION` 时返回新的 `LayoutError::VersionTooNew { found: u16, max: u16 }`。快照编码版本 `VERSION = 3` 不动。
- **验证**：`cargo test -p rorolala-layout version`
- **状态**：done 2026-12-01

### S7 增加 `rola support`

- **文件**：新建 `app/cli/rola/src/cmd_support.rs`，`app/cli/rola/src/main.rs`，新建 `app/cli/rola/i18n/cmd_support.yml`，`src/lib.rs`
- **改动**：按 `cmd_version.rs` 的形状新增只读命令：`#[command(node = "support")]`、`StateSupport`、`#[chain]`、`ResultSupport`、`#[renderer(buffer)]`、`#[metadata(EntrySupport)]` 与 `desc_support()`、`#[completion(EntrySupport)]` 与 `complete_support()`（`suggest!()`）。`main.rs` 加 `mod cmd_support;`。输出按 Decisions 的形状：`ROLA_PROTOCOL:` 列 `APIS`（id 四位补零、两个空格、API 名），`STORAGE_MAX_VERSION` 与 `LAYOUT_MAX_VERSION` 取两个常量，找到 Workspace 或 Vault 时再用 `WORKSPACE:`/`VAULT:` 加两行版本；版本不受支持时那两行换成 `unsupported` 形式并以 `EC_ERR_INCOMPATIBLE_VERSION` 退出，末尾给 `HINT:`。`src/lib.rs` 重新导出 `rorolala_daemon::APIS` 与两个版本常量，供 `support` 读取。中英文案写在 `cmd_support.yml`，按 Decisions 的分工：固定键与 action 名不翻译，状态词与提示句翻译。
- **验证**：`cargo test -p rola`，`cargo ci i18n`
- **状态**：done 2026-12-01

### S8 版本不支持时的诊断

- **文件**：`app/cli/rola/src/exit_codes.rs`，`app/cli/rola/i18n/exit_codes.yml`，`app/cli/rola/src/failure.rs`，`app/cli/rola/src/cmd_support.rs`
- **改动**：退役 `EC_ERR_DOCS_ARGUMENT = 255`，`docs` 的参数错误改走 `EC_ERR_UNMATCHED = 14`。新增 `EC_ERR_INCOMPATIBLE_VERSION: i32 = 255`，文档键 `exit_codes.incompatible_version`，en 与 zh-CN 各一句。`cmd_support` 在存储或布局版本更高、以及 `ActionError::NoCommonVersion` 时以该码退出；`failure.rs` 把 `ActionError::NoCommonVersion` 映射到该码。三种失败的句子写在 `cmd_support.yml`：存储版本更高、布局版本更高、协议无共同版本；句子说明是本构建更新 rola 还是换一个受支持的仓库，不出现迁移命令。`explain.rs` 由 `build.rs` 重新生成。
- **验证**：`cargo ci i18n`，`cargo test -p rola`
- **状态**：done 2026-12-01

### S9 测试协商、降级与版本边界

- **文件**：`tests/daemon/src/main.rs`，`tests/cli/src/main.rs`，`tests/storage/src/main.rs`，`modules/daemon`、`modules/storage`、`modules/layout` 的单元测试
- **改动**：覆盖同一 API 的新旧 id、无共同版本、未知 id、u16 边界、存储与布局版本更高与更低、`rola support` 在受支持与不受支持仓库上的输出。旧客户端无法被修改，测试只验证新端能拒绝或降级。`tests/daemon` 用一个只认识旧 id 的假端验证 `select` 与 `proc_action_by`，`tests/cli` 对 `support` 的输出逐行断言，`tests/storage` 对更高版本返回 `VersionTooNew`。
- **验证**：`cargo ci test`，`cargo ci integration-test`
- **状态**：done 2026-12-01

### S10 文档与变更记录

- **文件**：`book/app/daemon/actions.md`，`book/concepts/workspace.md`，`book/concepts/vault.md`，`modules/protocol/README.md`，`dev/CHANGELOG-DETAILS.md`
- **改动**：写 action 协商、API 与 id 的关系、旧 action 不变的原则、存储模型版本与布局模型版本、`rola support` 的字段。changelog 用 `feature`，`breaking: true`（线格式已收窄），scope `["app", "rola", "support"]` 与一条 `["modules", "protocol"]`，版本 `0.5.0`。
- **验证**：`python .agents/skills/write-documents/scripts/check_symbols.py book/app/daemon/actions.md modules/protocol/README.md`，`cargo ci doc`
- **状态**：done 2026-12-01

## Verification

这次改动碰到 daemon 协议、存储配置、布局记录与 CLI，按完整门禁运行：

1. `cargo ci fmt`
2. `cargo ci fmt-check`
3. `cargo ci i18n`
4. `cargo ci test`
5. `cargo ci clippy`
6. `cargo ci doc`
7. `cargo ci generated`
8. `cargo ci integration-test`
9. `cargo ci dotnet-lint`
10. `cargo ci dotnet-check`
11. `cargo ci check`

`cargo ci generated` 必须运行，注册表、FFI 头文件与 C# 绑定都会随 `capabilities` 与 `u16` 变化。`cargo ci i18n` 必须运行，S7 与 S8 会新增文案。

## Out of scope

- 旧树迁移与旧格式兼容路径。
- 每个 API 的实际降级实现。本轮只铺协商与选择的机制，现有调用方继续用编译期 id。
- `rola migrate` 的命令本体。只在诊断里给提示。
- 存储与布局的迁移工具。
- 节点格式本身，属于 `todo/plan-merkle-tree/README.md`。
- C# 界面改动与 C ABI 的版本查询。
- 逐命令强制版本门之外的版本策略：本轮只在打开 Workspace、Vault 与 Layout 的入口拒绝，不做运行中的二次检查。

## Revisions

| Date       | Base     | What changed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ---------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-01 | 3962068e | 草案改成正稿：裁定十条 OQ；退出码改为一码并用；版本门落在 `storage_set` 与 `Layout::open`；按实际代码修正文件路径                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 2026-12-01 | 3962068e | 执行完毕，以下与步骤原文不同：S3 就落地了 `EC_ERR_INCOMPATIBLE_VERSION` 与 `docs` 改走 `EC_ERR_UNMATCHED`（渲染器必须有码）；协议无共同版本的句子放在 `error/action.yml` 而非 `cmd_support.yml`（渲染器为所有命令共用），`failure.rs` 无需改动；`Supported` 与 `Chosen` 导出到 C ABI，因为每个 action 都生成 C 入口；`VersionTooNew` 落在 `set.rs` 的 `StorageConfigError` 上，集合级门是 `StorageSet::ensure_compatible`；布局标记同时进入 `Layout::as_files`，并改为先写临时文件再改名（并发写入会让读方读到半截）；`support` 读不到版本时用 `EC_ERR_CONFIG_UNREADABLE`；协商的端到端检查放在 `tests/vault-auth`（`tests/daemon` 没有执行 action 的命令）；第二条 changelog 用 `--allow-dirty`（同一对文件刚被第一条改写）；`error_map.hpp` 为新错误分支补了 `case`，cpp-bindgen 的 outcome 计数由 117 改为 119（上一提交未更新） |

## Open questions
