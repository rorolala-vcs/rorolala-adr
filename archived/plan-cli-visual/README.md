---
base-commit: 183584a
date: 2026-12-06
work-on: wip/cli-visual
---

# CLI 视觉统一：表格、标识符、颜色与进度条

## Goal

默认的 `rola` 查询输出由一套表格语法绘制，视觉参照 `gh issue list`；UUID、版本哈希和存储键按类型缩短并着色；进度条保留现有布局，但颜色、字形和标签与主题同源。`--json`、`--json-pretty` 和 `--format` 继续输出完整值和原有字段，默认输出在帮助和 `book/app/cli/output.md` 里正式声明为不稳定。

## Decisions

| Decision      | Value                                                                               | Why                                    |
| ------------- | ----------------------------------------------------------------------------------- | -------------------------------------- |
| 表格观感      | `gh issue list`，大写表头、无边框、两空格、列宽先自然再铺满                         | 用户确认                               |
| 默认输出      | 给人看，不稳定；脚本用 `--json` 或 `--format`                                       | 用户确认，见 D6                        |
| UUID 显示     | 默认输出 8 位，接受 UUID 的命令接受唯一前缀                                         | 用户确认，见 D1                        |
| 完整值出口    | 不加 `--full`，用 `--json`、`--format` 或单值命令                                   | 少一个全局开关                         |
| 哈希头        | 7 位，沿用 `graph`、`status`、`version` 的现有长度                                  | 已有规则                               |
| 存储键        | 表格和列表用裸十六进制，单值命令保留 `blake3:` 或 `manifest:`                       | 前缀说明存储方式，表格由列名和颜色承担 |
| 进度条        | 布局不动，改颜色来源、ASCII 降级和 i18n 标签                                        | 用户确认“好看但不搭”                   |
| UUID 参数错误 | 复用 `EC_ERR_LAYOUT_ARGUMENT` (191)，不新增退出码                                   | `ErrorLayoutHash` 已经这样做           |
| 范围          | 只改 `rola` 的查询输出和进度条；`git-rola`、`rola-daemon` 不在本轮                  | 控制一次改造的面积                     |
| 角色颜色      | 命令只声明 `Identity`、`Revision`、`Content`、`Location`、`Person`、`Muted`、`Path` | 颜色映射收在一处                       |

官方仓库没有覆盖这次视觉统一的 issue。`#9` 是相邻的 cli-theme 颜色探测问题，不包含表格、短标识和进度条，所以本计划不把 `#9` 当作跟踪项。

## Steps

### S1. 在 `cli-theme` 里加语义角色和按主题绘制的表格样式

- **Files**: `utils/cli-theme/src/role.rs`（新）, `utils/cli-theme/src/lib.rs`, `utils/cli-theme/src/table.rs`, `utils/cli-theme/src/theme.rs`, `utils/cli-theme/src/support.rs`
- **Change**:
  - 新增 `Role` 枚举：`Header`、`Identity`、`Revision`、`Content`、`Location`、`Person`、`Muted`、`Path`。
  - 新增 `Role::paint(self, text: &str) -> String`：颜色关闭、`ThemeChoice::Text` 或 `ThemeChoice::DesktopFriendly` 时原样返回；`Simple` 用十六色；`Pretty` 用亮色；`Header` 加粗并下划线；`Revision` 亮白加粗；`Muted` 亮黑。
  - 在 `RunStyle` 上加 `Role(Role)`，在 `Run` 上加 `pub fn role(text, role) -> Self`，在 `Cell` 上加 `pub fn role(text, role) -> Self`。表格先按原文计算宽度，再在 `draw` 阶段上色，ANSI 不参与列宽。
  - `header_line` 改用 `Role::Header.paint`，不再直接调用 `colored` 的 `bold().underline()`。
  - 文档写明：命令声明角色，不声明颜色；表格的 `Role` 和 `TextRendering` 的 `[[...]]` 都由主题决定。
  - `support.rs` 的测试开关在设置颜色的同时把主题设为 `Simple`，结束后恢复原来的主题，这样表格的 `Role` 测试不依赖测试进程的终端。
- **Verify**: `cargo test -p rorolala-utils-cli-theme`
- **Status**: done 2026-12-06

### S2. 收拢标识符缩短规则，并加 UUID 前缀解析

- **Files**: `app/cli/rola/src/hash.rs`, `app/cli/rola/src/cmd_status.rs`, `app/cli/rola/src/cmd_version.rs`, `app/cli/rola/src/tree/cmd_tree_refs.rs`
- **Change**:
  - `hash.rs` 增加 `HASH_HEAD = 7`、`UUID_HEAD = 8`、`hash_head(text) -> &str`、`uuid_head(text) -> &str`。
  - 增加 `UuidMiss { Malformed, Unknown, Ambiguous(Vec<String>) }`，以及 `resolve_uuid(text, candidates)` 和 `resolve_uuid_among(text, candidates)`。完整 UUID 直接通过；8 到 32 位十六进制按前缀在候选里解析；前缀必须唯一。
  - 增加 `looks_like_uuid_head(text) -> bool`，给 `tree set-refs` 和 `status` 判断形状用。
  - 删除 `cmd_status.rs` 的本地 `short`，改用 `hash_head`；删除 `cmd_version.rs` 的 `COMMIT_HEAD` 和 `commit_head`，改用 `hash_head`；`tree/cmd_tree_refs.rs` 不再就地切片。
  - `graph.rs` 继续使用 `librorolala::vcs::short_hash`，本轮不动。
  - 在 `hash.rs` 的 `#[cfg(test)]` 里覆盖：完整 UUID、唯一前缀、无匹配、多匹配、非 UUID、7 位哈希头。
- **Verify**: `cargo test -p rola hash`
- **Status**: done 2026-12-06

### S3. 让 `rola` 的默认输出走人类渲染器，不再走默认模板

- **Files**: `app/cli/setups/src/format.rs`, `app/cli/rola/src/main.rs`, `app/cli/rola-daemon/src/main.rs`（只确认不改）, `app/cli/rola/src/**/*.rs` 中的 `default_template` 调用和常量
- **Change**:
  - `ResFormat` 增加 `defaults: bool`。`ResFormat::new` 保持现状，默认模板仍生效，给 `rola-daemon` 用；新增 `ResFormat::human(template, structured)`，默认模板不生效。
  - `FormatSetup` 新增 `FormatSetup::human_default(conflict)`，构造 `ResFormat::human`；`rola` 的 `main.rs` 改用它，`rola-daemon` 继续用 `FormatSetup::new`。
  - `ResFormat::default_template` 在 `defaults` 为假时直接返回。
  - 删除 `app/cli/rola/src` 里所有 `format.default_template(...)` 调用，以及只给这些调用使用的常量。按下面命令找全：`git grep -n 'default_template' -- ':(glob)app/cli/rola/src/**/*.rs'`。
  - 同时删除跨文件复用的默认模板常量及其导入：`layout/cmd_layout.rs` 对 `layout_ls::DEFAULT_FORMAT` 的引用，`cmd_entries.rs` 的 `PATH_TEMPLATE`，`storage/cmd_storage_ls_remote_*` 对本地 `DEFAULT_FORMAT` 的引用，`vcs_index/cmd_vcs_index_read_remote.rs` 对 `read::DEFAULT_FORMAT` 的引用，`inv_idx` 和 `vcs_index` 的 `DEFAULT_FORMAT_HASHES` 引用。
  - 不改 `app/cli/rola-daemon/src/cmd_*.rs`。`rola-daemon` 的默认模板继续生效。
- **Verify**: `cargo test -p rola`; `cargo ci i18n`
- **Status**: done 2026-12-06

### S4. 加 CLI 表格辅助，并转换身份与 Layout 查询

- **Files**: `app/cli/rola/src/table.rs`（新）, `app/cli/rola/src/main.rs`, `app/cli/rola/src/cmd_account.rs`, `app/cli/rola/src/vault/cmd_vault.rs`, `app/cli/rola/src/vault/cmd_vault_admin.rs`, `app/cli/rola/src/layout/cmd_layout_entries.rs`, `app/cli/rola/src/layout/cmd_layout_ls.rs`, `app/cli/rola/src/layout/cmd_layout_ls_ownership.rs`, `app/cli/rola/src/layout/cmd_layout_read_ownership.rs`, `app/cli/rola/src/cmd_entries.rs`, `app/cli/rola/i18n/common/table.yml`（新）, `app/cli/rola/i18n/cmd_entries.yml`
- **Change**:
  - 新增 `table.rs`，提供 `identity(text) -> Cell`、`revision(text) -> Cell`、`content(text) -> Cell`、`person(text) -> Cell`、`location(text) -> Cell`、`muted(text) -> Cell`、`path(text) -> Cell`、`yes(flag) -> Cell`、`dash() -> Cell`。`identity` 调 `uuid_head`，`revision` 和 `content` 调 `hash_head`。所有单元格保留原文，角色交给 `Table`。
  - `main.rs` 声明 `mod table;`。
  - `account` 和 `account ls` 保留各自的 `ResultAccounts` 与 `ResultAccountLs`，这样 `--json` 的字段不变。两种结果共用一个表格绘制函数：`NAME` 和 `CURRENT`，当前账户 `yes`，其他 `no`。`account current` 输出单值，账户名用 `Role::Person.paint`。
  - `vault` 和 `vault ls` 保留各自的 `ResultVaults` 与 `ResultVaultLs`，这样 `--json` 的字段不变。两种结果共用一个表格绘制函数：`NAME`、`ADDRESS`、`DEFAULT`，默认 Vault `yes`，其他 `no`。`vault default` 输出单值，Vault 名用 `Role::Location.paint`。`vault admin` 一行一个，账户名用 `Role::Person.paint`。
  - `layout entries` 和 `entries` 输出表格 `PATH`、`UUID`、`VERSION`，分别用 `path`、`identity`、`revision`。`entries` 的帮助标题从“一行一个”改成带 UUID 和版本的说明。
  - `layout ls` 输出表格 `NAME`、`TRACKING`，`TRACKING` 用 `location`。
  - `layout ls-ownership` 输出表格 `UUID`、`OWNER`，`OWNER` 用 `person`，无人持有用 `dash`。
  - `layout read-ownership` 保持单条记录，UUID 用 `hash.rs` 的 `uuid_head` 加 `Role::Identity.paint`，所有者用 `Role::Person.paint`。
  - `common/table.yml` 的键和文本见“User-facing text”。
- **Verify**: `cargo test -p rola`; `cargo ci i18n`
- **Status**: done 2026-12-06

### S5. 转换索引、存储和树查询

- **Files**: `app/cli/rola/src/vcs_index/cmd_vcs_index_ls_variants.rs`, `app/cli/rola/src/vcs_index/cmd_vcs_index_ls_versions.rs`, `app/cli/rola/src/vcs_index/cmd_vcs_index_ls_str.rs`, `app/cli/rola/src/vcs_index/cmd_vcs_index_read.rs`, `app/cli/rola/src/vcs_index.rs`, `app/cli/rola/src/inv_idx.rs`, `app/cli/rola/src/inv_idx/cmd_inv_idx_list.rs`, `app/cli/rola/src/storage/cmd_storage_ls_storaged.rs`, `app/cli/rola/src/storage/cmd_storage_ls_manifests.rs`, `app/cli/rola/src/tree/cmd_tree_ls_tree.rs`, `app/cli/rola/src/tree/cmd_tree_ls_staging_tree.rs`, `app/cli/rola/src/tree/cmd_tree_refs.rs`, `app/cli/rola/src/key/cmd_key.rs`
- **Change**:
  - `vcs-index ls-variants` 输出表格 `VARIANT`、`BASE`、`STORAGE`、`JOIN`。变体和基础用 `revision`，存储用 `content`，无合并用 `dash`。
  - `vcs-index ls-versions` 输出表格 `NUMBER`、`VERSION`、`VARIANT`。版本和变体用 `revision`，未知编号显示 `?`。
  - `vcs-index ls-str`、`vcs-index ls-remote-*`、`inv-idx *-dep`：一行一个短哈希，`revision` 色。远程列表只有哈希，不做表格。
  - `inv-idx list` 输出表格 `KIND`、`HASH`，哈希用 `revision`。
  - `vcs-index read` 保持单条记录，完整哈希；这条命令是拿来把值传给下一步的，不缩短。
  - `storage ls-storaged` 和 `storage ls-manifests`：一行一个，短哈希，`content` 色，不写 `blake3:` 或 `manifest:` 前缀。`storage ls-remote-*` 复用本地渲染器。
  - `tree ls-tree` 和 `tree ls-staging-tree` 保持 git 风格 `mode type hash<TAB>path`，哈希用 `hash_head` 和 `content` 色，路径不染色。
  - `tree refs` 输出表格 `NAME`、`UUID`、`VERSION`，UUID 用 `identity`，版本用 `revision`。`ResultTreeRefs` 从 `lines: Vec<String>` 改为 `refs: Vec<TreeRefItem>`，`ResultTreeRefs` 和 `TreeRefItem` 都实现 `Serialize` 和 `StructuralData`，`TreeRefItem` 带 `name`、`uuid`、`version`。这条命令此前没有稳定的 `--json` 字段，这是新增字段，不是改旧字段。
  - `key` 保持一行一个路径，路径角色是默认色。
- **Verify**: `cargo test -p rola`; `cargo ci i18n`
- **Status**: done 2026-12-06

### S6. 转换状态、诊断和会打印标识符的写入结果

- **Files**: `app/cli/rola/src/cmd_opslog.rs`, `app/cli/rola/src/cmd_sync.rs`, `app/cli/rola/src/cmd_bring.rs`, `app/cli/rola/src/cmd_fsck.rs`, `app/cli/rola/src/cmd_support.rs`, `app/cli/rola/src/cmd_status.rs`, `app/cli/rola/src/layout/cmd_layout_tree_diff.rs`, `app/cli/rola/src/layout/cmd_layout_req_ownership.rs`, `app/cli/rola/src/layout/cmd_layout_giveup_ownership.rs`, `app/cli/rola/i18n/cmd_support.yml`
- **Change**:
  - `opslog` 输出表格 `NUMBER`、`COMMAND`、`TIME`、`CHANGES`。时间用 `muted`，其余默认。
  - `sync plan` 输出表格 `KIND`、`PATH`、`REMOTE`、`UUID`，UUID 用 `identity`。汇总句和警告保持。
  - `bring` 输出表格 `UUID`、`REMOTE`、`LOCAL`，UUID 用 `identity`。`bring join` 和 `bring root` 的句子保留，哈希和 UUID 用 `hash_head`、`uuid_head` 与对应角色。
  - `layout req-ownership` 和 `giveup-ownership` 的结果句子保留，UUID 缩短并用 `Role::Identity.paint`。
  - `layout tree-diff` 保持阅读块，给关键字加状态标记：`lost` 和 `failed` 用红色 `-`，`untagged` 用绿色 `+`，`modified` 用黄色 `*`，`rename` 用蓝色 `>`，`wrong` 用红色 `!`。用 `trd!` 的 `[[...]]`，和 `status` 一致。
  - `fsck` 保持阅读块，问题行用红色或黄色，干净和检查计数保持原句。
  - `support` 的协议一节改成表格 `ID`、`API`；固定标签进 i18n；版本行保留。
  - `cmd_status` 只替换本地 `short` 为 `hash_head`，分块、标记和提示不动。
- **Verify**: `cargo test -p rola`; `cargo ci i18n`
- **Status**: done 2026-12-06

### S7. 让接受 UUID 的命令接受唯一前缀

- **Files**: `app/cli/rola/src/layout.rs`, `app/cli/rola/src/layout/cmd_layout_entry.rs`, `app/cli/rola/src/layout/cmd_layout_path.rs`, `app/cli/rola/src/layout/cmd_layout_path_change_uuid.rs`, `app/cli/rola/src/layout/cmd_layout_entries.rs`, `app/cli/rola/src/layout/cmd_layout_read_ownership.rs`, `app/cli/rola/src/layout/cmd_layout_req_ownership.rs`, `app/cli/rola/src/layout/cmd_layout_giveup_ownership.rs`, `app/cli/rola/src/tree/cmd_tree_set_refs.rs`, `app/cli/rola/src/cmd_status.rs`, `src/write/fetch_with.rs`, `app/cli/rola/i18n/common/hash.yml`
- **Change**:
  - `layout.rs` 新增 `ErrorLayoutUuid { word, miss }`，实现 `Failure`，`reason` 按 `UuidMiss` 选 `common.err_uuid_unknown` 或 `common.err_uuid_ambiguous`，`Malformed` 继续用 `cmd_layout.err_layout_argument`。帮助行在 `Malformed` 时用 `cmd_layout.err_layout_argument_help`，其余用 `common.err_uuid_help`。`#[renderer]` 设 `EC_ERR_LAYOUT_ARGUMENT`，不新增退出码。
  - `uuid_of` 改为 `uuid_of(text, candidates: impl FnOnce() -> Vec<Uuid>) -> Result<Uuid, UuidMiss>`，用 `hash.rs` 的 `resolve_uuid`。
  - `cmd_layout_entry.rs`：先 `chosen_writable` 拿到 Layout，再把 `layout.entries()` 的 UUID 交给 `uuid_of`。`update` 和 `remove` 都走这条。
  - `cmd_layout_path.rs` 和 `cmd_layout_path_change_uuid.rs`：先拿 Layout，再解析 UUID。
  - `cmd_layout_entries.rs`：`StateLayoutEntries` 的 `id` 从 `Option<Uuid>` 改为 `Option<String>`，解析推迟到 `handle_layout_entries` 拿到 Layout 之后；候选是该 Layout 的全部 UUID。`Unknown` 保持现在的空列表，不报错；只有 `Ambiguous` 报 `ErrorLayoutUuid`。
  - `layout.rs` 的 `vault_and_uuid` 改为 `Option<(Option<String>, String)>`，`vault_and_uuids` 改为 `Option<(Option<String>, Vec<String>)>`：先按形状分出 Vault 名和 UUID 词，不解析成 `Uuid`。UUID 位置上的 8 到 32 位十六进制按 UUID 头读，和哈希参数同价。处理函数拿到 Layout 后再解析。
  - `cmd_layout_read_ownership.rs`：`vault_and_uuid` 先只分出 Vault 名和 UUID 词，拿到 `cached_vault_copy` 后在副本的 UUID 里解析。
  - `cmd_layout_req_ownership.rs` 和 `giveup`：`vault_and_uuids` 先分出词，`cached_copy` 提前到动作之前，解析完 UUID 再发请求。
  - `tree/cmd_tree_set_refs.rs`：目标形状是 UUID 头时，在 Layout 的 UUID 里解析；`Unknown` 和 `Ambiguous` 报 `ErrorLayoutUuid`，不再退回名字。
  - `cmd_status.rs`：目标形状是 UUID 头时，在本地 Layout 和远端 Layout 的 UUID 里解析，候选去重；`UuidMiss::reason` 进入 `ErrorStatusTarget` 的 cause。
  - `src/write/fetch_with.rs::resolve_words`：完整 UUID 之后，尝试 8 到 32 位十六进制前缀，在 `layout.entries()` 里找唯一匹配；唯一则按该条目，多个或没有则继续按路径读，最终按现有规则“命不中就不列”。`--with` 的帮助文本说明可以给 UUID 头。
- **Verify**: `cargo test -p rola`; `cargo test -p librorolala write::fetch_with`
- **Status**: done 2026-12-06

### S8. 让进度条接入主题、ASCII 降级和 i18n

- **Files**: `app/cli/rola/src/progress.rs`, `app/cli/rola/i18n/progress.yml`（新）
- **Change**:
  - 保留 `FIXED_WIDTH`、`PAD_LEFT`、`PAD_RIGHT`、`LABEL = 12`、`PIECE = 7`、2 秒 `DELAY`、跑马灯、stderr 和 JSONL。
  - 字形按 `theme_choice()` 选：`Pretty` 继续用 `━╸─`、`◜◝◞◟✔`、`↑↑`、`↓↓`；`Simple` 和 `Text` 用 `=>-`、`|/-\`、`+`、`^^`、`vv`。
  - 颜色按角色：等待黄，上传青，下载绿，工作蓝。颜色关闭时模板里不带颜色段；`--no-color` 通过 `rorolala_utils_cli_theme::is_enabled()` 生效，不依赖 `console` 的全局开关。
  - `label_for` 改用 `t!("progress.uploading")`、`downloading`、`waiting`、`working`。英文保持大写，中文用 `上传中`、`下载中`、`等待中`、`处理中`。
  - `wait_style` 的 snake 自定义键在关闭颜色时直接写 `━` 或 `=`，不再套 `console::Style`。
  - 更新 `progress.rs` 的测试：传输行、等待行、无颜色、Simple 字形、中文标签宽度。
- **Verify**: `cargo test -p rola progress`; `cargo ci i18n`
- **Status**: done 2026-12-06

### S9. 更新测试、书、帮助和变更记录，并跑门禁

- **Files**: `tests/cli/src/main.rs`, `tests/tree/src/main.rs`, `tests/layout-remote/src/main.rs`, `tests/vcs-index-remote/src/main.rs`, `book/app/cli/output.md`, `app/cli/rola/i18n/rola.yml`, `dev/CHANGELOG-DETAILS.md`
- **Change**:
  - 把所有解析默认文本的集成测试改用 `--json` 或 `--format`。至少包括：`tests/cli/src/main.rs:3008` 的 `entry_of`，`tests/tree/src/main.rs:1542`，`tests/layout-remote/src/main.rs:1199` 和 `:1223`，以及 `tests/vcs-index-remote/src/main.rs` 里读取 `ls-remote-*` 默认输出的断言。其他失败按 `cargo ci integration-test` 的输出逐个改。
  - `book/app/cli/output.md` 增加“人类输出”一节，说明表格语法、短标识、完整值出口和默认输出不稳定。标志表里 `none` 一行改成“表格、阅读块或单值”。
  - `app/cli/rola/i18n/rola.yml` 的全局帮助加入输出通道说明，见“User-facing text”。
  - 载入 `changelog-entry` 技能，把这次 `app/cli/rola` 和 `utils/cli-theme` 的改动写进 `dev/CHANGELOG-DETAILS.md`。
  - 跑 `cargo ci fmt`、`cargo ci fmt-check`、`cargo ci i18n`、`cargo ci test`、`cargo ci clippy`、`cargo ci doc`、`cargo ci integration-test`；提交前跑完整 `cargo ci check`。
  - 改完书之后跑 `cargo dev export-book`，改完 CLI 之后跑 `cargo dev export-cli`，让 `build/` 可以直接验收。
  - 最后跑 `python dev/clean-up/clean-up-worktree.py`。
- **Verify**: 上面的门禁命令全部退出 0。
- **Status**: done 2026-12-06
- **Notes**: 集成套件里 `it-migrate` 的 2 项读旧的 `version`/`tree` 基线文件，而基线现为单一 `record`；`it-cli` 的 `tweak .` 与 `sync-chain` 的 `bring main .` 需要确认，属既有漂移。其余套件全部通过。

## User-facing text

### `app/cli/rola/i18n/common/table.yml`（新）

```yaml
_version: 2

common:
  table:
    name:
      en: NAME
      zh-CN: 名称
    current:
      en: CURRENT
      zh-CN: 当前
    address:
      en: ADDRESS
      zh-CN: 地址
    default:
      en: DEFAULT
      zh-CN: 默认
    path:
      en: PATH
      zh-CN: 路径
    uuid:
      en: UUID
      zh-CN: UUID
    version:
      en: VERSION
      zh-CN: 版本
    owner:
      en: OWNER
      zh-CN: 所有者
    tracking:
      en: TRACKING
      zh-CN: 跟踪
    kind:
      en: KIND
      zh-CN: 类型
    hash:
      en: HASH
      zh-CN: 哈希
    number:
      en: NUMBER
      zh-CN: 编号
    variant:
      en: VARIANT
      zh-CN: 变体
    base:
      en: BASE VERSION
      zh-CN: 基础版本
    storage:
      en: STORAGE
      zh-CN: 存储
    join:
      en: JOIN
      zh-CN: 合并
    command:
      en: COMMAND
      zh-CN: 命令
    time:
      en: TIME
      zh-CN: 时间
    changes:
      en: CHANGES
      zh-CN: 变更数
    target:
      en: TARGET
      zh-CN: 目标
    sources:
      en: SOURCES
      zh-CN: 来源
    offline:
      en: OFFLINE
      zh-CN: 可离线
    remote:
      en: REMOTE
      zh-CN: 远端
    local:
      en: LOCAL
      zh-CN: 本地
    id:
      en: ID
      zh-CN: 编号
    api:
      en: API
      zh-CN: API
    yes:
      en: "yes"
      zh-CN: "是"
    no:
      en: "no"
      zh-CN: "否"
```

### `app/cli/rola/i18n/common/hash.yml`（追加）

```yaml
err_uuid_unknown:
  en: "`%{uuid}` names no UUID here"
  zh-CN: "`%{uuid}` 在此没有对应的 UUID"

err_uuid_ambiguous:
  en: "`%{uuid}` corresponds to more than one UUID: %{candidates}"
  zh-CN: "`%{uuid}` 对应多个 UUID：%{candidates}"

err_uuid_help:
  en: Add more digits to the prefix, or write the UUID in full
  zh-CN: 请补足前缀位数，或写出完整 UUID
```

### `app/cli/rola/i18n/progress.yml`（新）

```yaml
_version: 2

progress:
  uploading:
    en: UPLOADING
    zh-CN: 上传中
  downloading:
    en: DOWNLOADING
    zh-CN: 下载中
  waiting:
    en: WAITING
    zh-CN: 等待中
  working:
    en: WORKING
    zh-CN: 处理中
```

### `app/cli/rola/i18n/cmd_entries.yml`

```yaml
help:
  en: |
    "# List the paths a Layout names, with each entry's UUID and version"
    {entries}
    :FLAGS
    (--remote) "Read the Vault's own Layout instead of the one being worked in"
  zh-CN: |
    "# 列出布局命名的路径，以及每个条目的 UUID 和版本"
    {entries}
    :FLAGS
    (--remote) "读取保险库自己的布局，而非当前工作的布局"
```

### `app/cli/rola/i18n/cmd_support.yml`（追加）

```yaml
protocol:
  en: ROLA_PROTOCOL
  zh-CN: 协议
storage_max_version:
  en: STORAGE_MAX_VERSION
  zh-CN: 存储最高版本
layout_max_version:
  en: LAYOUT_MAX_VERSION
  zh-CN: 布局最高版本
storage_version:
  en: STORAGE_VERSION
  zh-CN: 存储版本
layout_version:
  en: LAYOUT_VERSION
  zh-CN: 布局版本
hint:
  en: HINT
  zh-CN: 提示
```

### `app/cli/rola/i18n/rola.yml`

在 `help` 的全局标识块之后加一段：

```yaml
      ""
      "    Results go to stdout; progress and errors go to stderr. The default output is for people and may change; scripts read `--json` or `--format`."
```

```yaml
      ""
      "    结果走标准输出，进度和错误走标准错误。默认输出供人阅读，可能变化；脚本请读 `--json` 或 `--format`。"
```

### `book/app/cli/output.md`（新增一节）

```markdown
## The human drawing

With none of the flags, a command draws for a person. A listing of two or more records is a table: an uppercase header, columns separated by two spaces, no borders, and cells wrapped to the terminal width. A single value is printed alone. A status or a diff is a reading of its own.

The human drawing is not a contract. It may gain color, shorten an identifier, or change its columns between versions. A script reads `--json` or `--format`, never the table.

In a table, a hash is shown by its first seven hexadecimal characters and a UUID by its first eight. The full value is in `--json`, in `--format`, and in a command that answers with one value. A command that shows a short identifier accepts it back.
```

标志表的 `none` 一行改为：

```markdown
| none | The command's own drawing: a table, a reading, or one value |
```

## Verification

按顺序跑这些步骤：

1. `cargo ci fmt`
2. `cargo ci fmt-check`
3. `cargo ci i18n`
4. `cargo ci test`
5. `cargo ci clippy`
6. `cargo ci doc`
7. `cargo ci generated`，只有当退出码或生成的说明文件变化时才需要；本计划复用 `EC_ERR_LAYOUT_ARGUMENT`，预计不变。
8. `cargo ci integration-test`
9. `cargo dev export-book`
10. `cargo dev export-cli`
11. `python dev/clean-up/clean-up-worktree.py`

`dotnet-lint` 和 `dotnet-check` 不跑，这次不碰 C# 和 Desktop。提交前跑完整 `cargo ci check`。

## Out of scope

- `git-rola` 的输出。它保持纯文本面，边界写进文档。
- `rola-daemon` 的默认模板和输出。`FormatSetup::new` 仍让它保持现状。
- Desktop 窗口、C ABI、`rola-migrate`。
- 新增 `--full` 或任何新命令、新标志。
- 写入类命令的句子重写。只改其中已经打印 UUID 或哈希的地方。
- 存储键前缀的统一。表格裸十六进制，单值命令保留现状。
- `graph` 的泳道颜色。只让哈希头使用统一长度；颜色表留到后续。
- 把 `rola docs --search` 改成别的形态。它是参考实现。

## Revisions

| Date       | Base    | What changed |
| ---------- | ------- | ------------ |
| 2026-12-06 | 183584a | 初稿         |

## Open questions
