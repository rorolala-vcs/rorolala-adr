---
base-commit: 4eb50fd
date: 2026-12-02
work-on: wip/daemon-web
---

# `rola-daemon --web` 只读 Vault 浏览器

## Goal

`rola-daemon` 增加一个只读 HTTP 视图，绑定 `127.0.0.1`，把注册表里的 Vault 摊成 Layout、Members、Index 和条目页。它由 `[web]` preference 控制，支持三套内嵌 CSS 和一份外部覆盖 CSS，不提供任何写操作，也不发送内容字节。

## Decisions

| Decision                       | Value                                                                                  | Why                                                                          |
| ------------------------------ | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 暴露方式                       | 只绑 loopback，只读，无认证                                                            | 用户选择第一版这样做，认证与局域网留给后续                                   |
| 启用方式                       | `--web` / `--no-web` 覆盖本次运行，未写时看 `web.web`                                  | 运行参数优先于机器偏好                                                       |
| 端口                           | `web-http-port`，默认 `7718`，第一版没有 `--web-port`                                  | 端口属于机器配置，运行参数只保留 `--web` 和 `--css`                          |
| 样式                           | `web-style` 取 `default`、`drafting`、`retro`，`web-style-override` 叠加在内嵌样式之后 | 三套样式内嵌，外部文件只做覆盖                                               |
| 外部 CSS                       | `--css <FILE>` 覆盖本次运行的 `web-style-override`                                     | 与 `--web` 一致，运行参数优先                                                |
| CSS 路径                       | 按写出的路径打开，相对路径相对 daemon 进程的工作目录                                   | 不做额外解析规则，`web-style-override` 在服务里最好写绝对路径                |
| `--css` 不带 `--web`           | 拒绝，退出码 `EC_ERR_ARGUMENT` 32                                                      | 没有 web 就没有东西可加样式，静默忽略会藏住笔误                              |
| `--web` 与 `--no-web` 同时出现 | 拒绝，退出码 `EC_ERR_ARGUMENT` 32                                                      | 两个相反的开关同时写是命令行错误                                             |
| `web.web` 键名                 | 保留用户给的 `web.web`                                                                 | 用户指定，不擅自改成 `web.enabled`                                           |
| HTTP 实现                      | `axum 0.8`，跑在 `rola-daemon` 进程内的一个后台线程                                    | daemon 已有 tokio，axum 处理路由和请求解析，线程让阻塞的 daemon 入口保持原样 |
| HTML                           | 第一版手写 HTML 并集中转义；askama 模板留到页面拆模板时再引入                          | 先让路由和真实数据跑通，模板引擎不阻塞页面                                   |
| 代码位置                       | `app/cli/rola-daemon/src/web/`，不放进 `modules/daemon`                                | 运行时文字与模板属于程序，preference schema 仍由 `modules/daemon` 拥有       |
| 页面范围                       | Layout、Members、Index、条目 Entry、Versions、Tree                                     | 与草稿的页面地图一致                                                         |
| GUI 偏好页                     | 两个 daemon GUI 都支持 bool、数字（范围、整数与小数）、文本、文件选择、目录选择        | 用户选择完整支持，Windows 由本轮验证，GTK 由用户稍后验证                     |
| 搜索                           | 只做 owner 与 kind 过滤，不做自由文本搜索                                              | 第一版不引入索引后端                                                         |
| 内容                           | 不提供 `?raw`，页面只给 hash 与计数                                                    | 内容字节是单独的安全与带宽决定                                               |
| 嵌套 Vault                     | 只服务注册表里的顶层 namespace                                                         | 子 Vault 的合成视图留给后续                                                  |
| 分页与编号缓存                 | 第一版一次渲染完整列表，版本号按请求计算                                               | 先让页面正确，再测量大 Vault 的成本                                          |
| 页面标题                       | H1 与浏览器标题取 namespace 名，Vault 名在概要里显示                                   | 用户确认草稿的映射：标题默认就是 namespace，描述来自 `vault.toml`            |
| 描述                           | H1 下的文字取 `[vault_config] vault_description`，Vault 名取 `vault_name`              | 草稿与用户的默认值样例一致                                                   |
| 生产页的样式切换               | 只做 `?theme=light` 与 `?theme=dark`，样式来自 `web-style`                             | `draft style` 按钮不进生产页面                                               |

## Steps

### S1. 增加 `[web]` preference 节、数值与字符串 kind、编辑器元数据

- **Files**: `modules/daemon/src/preference.rs:45`, `modules/daemon/src/preference.rs:296`, `modules/daemon/src/preference.rs:636`, `modules/daemon/build.rs:930`, `modules/daemon/build.rs:1150`, `modules/daemon/src/preference_schema.rs`, `dev/daemon-schema/src/lib.rs:39`, `dev/daemon-schema/src/lib.rs:180`, `app/daemon-win/src/preferences.generated.h`, `app/daemon-linux/src/preferences.generated.h`, `app/cli/rola-daemon/src/errors.rs:467`, `app/cli/rola-daemon/i18n/normal.yml:238`
- **Change**: `Preference` 增加 `web: Web` 字段与 `web()` / `web_mut()` 访问器。新增 `Web` 结构体，字段与文档如下：`web: bool` 默认 `false`；`web_http_port: u16` 默认 `7718`，带 `#[preference(range = 1..=65535)]`；`web_style: String` 默认 `"default"`；`web_style_override: String` 默认空，带 `#[preference(editor = file)]`。`Web` 实现 `Default`。`build.rs` 的 `PreferenceValueKind` 增加 `Integer`、`Decimal`、`String`，生成 `PreferenceKind` 三个新变体，以及 `PreferenceEditor { Text, File, Directory }`。`PreferenceKey` 增加 `minimum: f64`、`maximum: f64`、`integer: bool`、`editor: PreferenceEditor`。新增 `#[preference(range = 1..=65535)]` 与 `#[preference(editor = file|directory)]` 的读取，默认范围随类型取，字符串默认 `Text`。生成 `parse_u16`、`parse_f64`、`parse_string`，并拒绝超出范围的值。`dev/daemon-schema` 读这些字段，C header 的 `PreferenceKind` 增加 `INTEGER`、`DECIMAL`、`STRING`，新增 `PreferenceEditor`，`PreferenceEntry` 增加 `minimum`、`maximum`、`integer`、`editor`。`app/cli/rola-daemon/src/errors.rs` 的 `PreferenceKind` match 增加 `Integer`、`Decimal`、`String`，`normal.yml` 增加 `cfg.kind_integer`、`cfg.kind_decimal`、`cfg.kind_string`。构建后更新 `preference_schema.rs` 与两个 `preferences.generated.h`。
- **Verify**: `cargo ci test -p rorolala-daemon`, `cargo ci generated`, `cargo ci fmt-check`
- **Status**: done 2026-12-02

### S1b. 让两个 daemon GUI 按 kind 和 editor 画控件

- **Files**: `app/daemon-win/src/ui_preferences.c:40`, `app/daemon-win/src/ui_preferences.c:190`, `app/daemon-linux/src/ui_preferences.c:40`, `app/daemon-linux/src/ui_preferences.c:130`
- **Change**: GTK 与 Win32 的偏好页按 `PreferenceKind` 分派：`Bool` 保持复选框；`Integer` 用数字输入，范围取 `minimum` 到 `maximum`，不接受小数；`Decimal` 用数字输入，允许小数；`String` 用单行文本。`PreferenceEditor::File` 为文本加 Browse 按钮，打开文件选择器；`PreferenceEditor::Directory` 打开目录选择器。写入仍走 `rola-daemon cfg <KEY> <VALUE>`，读取仍走现有的 `preferences_load`。Win32 用 `GetOpenFileNameW` 选文件、`SHBrowseForFolderW` 选目录；GTK 用 `GtkFileChooserNative` 或同类控件。控件为空串时照常写入空串，只有 `web-style-override` 的空串表示不加载覆盖表。
- **Verify**: `cargo dev daemon-gui`，Windows 窗口手工打开 Preferences 页，改 `web.web-http-port`、`web.web-style`、`web.web-style-override` 后重新读取；GTK 留给用户按同一清单验证。
- **Status**: pending

### S2. 解析 `--web`、`--no-web`、`--css` 并写帮助

- **Files**: `app/cli/rola-daemon/src/main.rs:58`, `app/cli/rola-daemon/src/cmd_start.rs:38`, new `app/cli/rola-daemon/src/web_options.rs`, `app/cli/rola-daemon/src/errors.rs`, `app/cli/rola-daemon/src/exit_codes.rs`, `app/cli/rola-daemon/i18n/normal.yml:3`
- **Change**: 新增 `WebSetup`，像 `PortSetup` 一样在任何命令之前从 argv 取走 `--web`、`--no-web`、`--css <FILE>`。`ResWeb` 解析出 `enabled: bool`、`port: u16`、`style: WebStyle`、`override_css: Option<PathBuf>`。优先级：`--web` / `--no-web` 高于 `web.web`；`--css` 高于 `web-style-override`；`web-style` 在两者都没有覆盖文件时生效。`WebStyle` 只接受 `default`、`drafting`、`retro`。`--web` 与 `--no-web` 同时出现返回 `ErrorWebFlags`，退出码 32；`--css` 在未启用 web 时返回 `ErrorWebCssNeedsWeb`，退出码 32；未知样式返回 `ErrorWebStyle`，退出码 31；端口不是 1 到 65535 返回 `ErrorWebPort`，退出码 31。`handle_start` 用 `Preference::read_or_default()` 读取 web 设置，再启动 server 和 daemon。帮助文本写：en 用法行 `rola-daemon [--port <PORT>] [--concurrency <N>] [--disable-auto-creation] [--web|--no-web] [--css <FILE>] [COMMAND]`，标志 `__--web__ Start the read-only web view`、`__--no-web__ Do not start the web view for this run`、`__--css__ <FILE> Serve FILE as the web style override`；zh-CN 用法行 `rola-daemon [--port <端口>] [--concurrency <N>] [--disable-auto-creation] [--web|--no-web] [--css <文件>] [命令]`，标志 `__--web__ 启动只读 web 视图`、`__--no-web__ 本次运行不启动 web 视图`、`__--css__ <文件> 将文件作为 web 样式覆盖表`。
- **Verify**: `cargo test -p rola-daemon`, `cargo ci i18n`
- **Status**: done 2026-12-02

### S3. 启动 loopback HTTP 服务并接管退出

- **Files**: `Cargo.toml:69`, `app/cli/rola-daemon/Cargo.toml:6`, new `app/cli/rola-daemon/src/web/mod.rs`, new `app/cli/rola-daemon/src/web/server.rs`, new `app/cli/rola-daemon/src/web/state.rs`, `app/cli/rola-daemon/src/cmd_start.rs:38`
- **Change**: 工作区依赖增加 `axum = "0.8"` 与 `askama = "0.14"`。`WebServer::start(ResWeb) -> Result<WebServer, WebStartError>` 先同步绑定 `127.0.0.1:<port>`，绑定失败返回端口错误；成功后在独立线程里建 tokio runtime，用 `axum::serve` 提供服务。`WebServer` 持有 shutdown 的 `oneshot::Sender` 与线程 `JoinHandle`，`Drop` 发停止信号并 join。`handle_start` 在 `daemon_begin_with` 之前启动 web，daemon 返回后 guard 被丢弃。`--web` 未启用时不建线程。外部 CSS 在启动时读入内存，读不到返回 `ErrorWebCss`，按来源取 31 或 32。
- **Verify**: `cargo test -p rola-daemon web::server`, `cargo ci fmt-check`
- **Status**: done 2026-12-02

### S4. 加 namespace 解析与 Vault 打开

- **Files**: new `app/cli/rola-daemon/src/web/routes.rs`, `app/cli/rola-daemon/src/web/state.rs`, new `app/cli/rola-daemon/src/web/error.rs`
- **Change**: `WebState` 保存注册表路径、`Preference`、`WebStyle` 与 `Option<Arc<str>>` 的外部 CSS。`GET /` 用 `Namespaces::read_serving` 列出每个 namespace、Vault 名与描述，指向 Vault 的目录不存在时标为不可达。`GET /{ns}/` 通过 `Namespaces::get` 取目录，要求 `vault.toml` 存在，用 `Vault::at` 打开，用 `rorolala_vault::read` 读配置。未知 namespace 或不是 Vault 的目录返回 404 页面。所有错误走统一的 `WebError` 与错误页。
- **Verify**: `cargo test -p rola-daemon web::state`
- **Status**: done 2026-12-02

### S5. 加 `WebText` 与 `i18n/web.yml`

- **Files**: new `app/cli/rola-daemon/src/web/text.rs`, new `app/cli/rola-daemon/src/web/page.rs`, new `app/cli/rola-daemon/i18n/web.yml`
- **Change**: `WebText` 持有页面标签、表头、字段名和错误句，`WebText::load()` 用 `t!` 填。`web.yml` 加入 `## Strings` 的全部键，`en` 与 `zh-CN` 都写全。`page.rs` 画页面外壳：产品名、三个主 tab、明暗链接和样式表链接，不出现草稿的 `draft style` 按钮。主题从查询参数 `?theme=light` / `?theme=dark` 读，写 `<body data-theme="...">`，没有参数时不写，让 CSS 跟随系统。
- **Verify**: `cargo ci i18n`, `python .agents/skills/write-documents/scripts/check_symbols.py app/cli/rola-daemon/i18n/web.yml`
- **Status**: done 2026-12-02

### S6. 内嵌三套 CSS 并加模板基础

- **Files**: new `app/cli/rola-daemon/assets/style.css`, new `app/cli/rola-daemon/assets/style-drafting.css`, new `app/cli/rola-daemon/assets/style-retro.css`, new `app/cli/rola-daemon/src/web/assets.rs`, `app/cli/rola-daemon/src/web/page.rs`
- **Change**: 从 `todo/draft-daemon-web/style.css`、`style-drafting.css`、`style-retro.css` 复制内容到 assets，去掉只用于静态样例的 `draft style` 按钮样式与 `:has()` 预览规则，保留明暗变量。`assets.rs` 用 `include_str!` 内嵌，路由 `/assets/style.css`、`/assets/style-drafting.css`、`/assets/style-retro.css`，配置了外部 CSS 时再加 `/assets/override.css`。响应 `Content-Type: text/css; charset=utf-8` 和 `Cache-Control: no-cache`。
- **Verify**: `cargo test -p rola-daemon web::assets`, `cargo ci fmt-check`
- **Status**: done 2026-12-02

### S7. 渲染 Layout 与 Members

- **Files**: new `app/cli/rola-daemon/src/web/pages/layout.rs`, new `app/cli/rola-daemon/src/web/pages/members.rs`, new `app/cli/rola-daemon/src/web/view.rs`, `app/cli/rola-daemon/src/web/routes.rs`
- **Change**: 用 `Vault::layout_if_there()` 打开 Layout，`Layout::paths()` 与 `Layout::entries()` 按 `Uuid` 合成路径树。Layout 页按缩进一次展开，支持 `?owner=` 与 `?kind=` 过滤，`owner=free` 表示无人持有。Members 页按 owner 分组，根是账号名与 `?`，下面挂原路径；目录行只作为路径上下文，文件条目只出现在自己的 holder 下。孤儿用 `Layout::orphans()`，分别列出没有路径的条目和没有条目的路径。没有 Layout 时显示空页，不创建目录。
- **Verify**: `cargo test -p rola-daemon web::layout`, `cargo test -p rola-daemon web::members`
- **Status**: done 2026-12-02

### S8. 渲染 Index

- **Files**: new `app/cli/rola-daemon/src/web/pages/index.rs`, `app/cli/rola-daemon/src/web/routes.rs`
- **Change**: 用 `VCSIndex::at(vault.get_root().join(VAULT_INDEX_DIR))` 打开索引，`VCSIndex::read_objects()` 异步列出 Versions、Variants、String (Creator)、String (Message)，版本号用 `version_num` 异步算。存储键用 `vault.storage_set()?.list_all_keys()` 与 `list_manifest_keys()`，只显示键和被引用数，不读大小与分块。树节点区块从 Layout 的 tree 条目取根键，用 `NodeSource` 读根节点的直接条目。索引不存在时显示空页，读不出来时显示错误页。
- **Verify**: `cargo test -p rola-daemon web::index`
- **Status**: done 2026-12-02

### S9. 渲染条目页与 Entry、Versions、Tree

- **Files**: new `app/cli/rola-daemon/src/web/pages/entry.rs`, `app/cli/rola-daemon/src/web/routes.rs`
- **Change**: 路由 `/{ns}/entries/{uuid}/`、`/{ns}/entries/{uuid}/versions/`、`/{ns}/entries/{uuid}/tree/`。Entry tab 显示 `Layout::entry(uuid)` 的字段；文件条目的 Content 是 variant 的 storage hash，树条目的同一位置显示根节点键。Versions tab 从当前 version 往根走，逐级读 version 与 variant，按链长算编号，列出 base、join、creator、message，并从索引里列出基于本链且未被任何 version 指向的未合入变体。Tree tab 只在 `EntryKind::Tree` 时出现，用根键与 `NodeSource` 显示直接子条目。文件条目不渲染 Tree tab。
- **Verify**: `cargo test -p rola-daemon web::entry`
- **Status**: done 2026-12-02

### S10. 加真实进程的 HTTP 集成检查

- **Files**: `tests/daemon/src/main.rs`, `tests/daemon/Cargo.toml`
- **Change**: 在现有 `tests/daemon` 程序里加 web 段。先用 `rola key generate web-test --install` 在 sandbox 里生成 daemon 身份。用 `librorolala::layout` 在一个 sandbox Vault 里写入两条路径和一个孤儿，用 `rola-daemon cfg web.web-http-port <自由端口>` 写端口，起 `rola-daemon --web --port <另一个自由端口>` 子进程。用 `std::net::TcpStream` 发 HTTP/1.1 `GET`，检查 `/` 列出 namespace，`/<ns>/` 列出路径，`/members/` 按 owner 分组，`/index/` 列出版本，`/entries/<uuid>/versions/` 列出链，`/assets/style.css` 返回 `text/css`。再用一次不带 `--web` 的进程检查连接被拒、未知路径返回 404、没有 `/raw` 路由。子进程用 `rorolala_utils_sandbox::serve` 的 `Serving` guard 管住，测试结束自动杀掉。
- **Verify**: `cargo ci integration-test`
- **Status**: done 2026-12-02

### S11. 写文档与变更记录

- **Files**: `app/cli/rola-daemon/README.md:3`, `book/concepts/daemon.md:49`, new `book/app/daemon/web.md`, `dev/CHANGELOG-DETAILS.md`
- **Change**: 在 `rola-daemon` 的 Introduction 与 Boundary 里说明 web 视图、它只读、以及它不拥有 Layout 和索引。`book/concepts/daemon.md` 的 The window 之后加 The web view 段，说明 `--web`、`--no-web`、`--css`、`[web]` 四个键和 loopback 限制。新增 `book/app/daemon/web.md`，列出三个主 tab、条目三 tab、路由与三套样式。用 `changelog-entry` 技能记录 `0.5.0` feature，scope 写 `app`、`rola-daemon`、`modules`、`daemon`。
- **Verify**: `cargo ci doc`, `cargo ci i18n`, `python .agents/skills/write-documents/scripts/check_symbols.py app/cli/rola-daemon/README.md book/concepts/daemon.md book/app/daemon/web.md`
- **Status**: done 2026-12-02

## Strings

页面与错误的最终文字。所有键放在 `app/cli/rola-daemon/i18n/web.yml`，`en` 与 `zh-CN` 成对出现。

| Key                                | en                                                                 | zh-CN                                                |
| ---------------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------- |
| `web.brand`                        | rola daemon --web                                                  | rola daemon --web                                    |
| `web.tab.layout`                   | Layout                                                             | 布局                                                 |
| `web.tab.members`                  | Members                                                            | 成员                                                 |
| `web.tab.index`                    | Index                                                              | 索引                                                 |
| `web.entry.entry`                  | Entry                                                              | 条目                                                 |
| `web.entry.versions`               | Versions                                                           | 版本                                                 |
| `web.entry.tree`                   | Tree                                                               | 树                                                   |
| `web.theme.light`                  | light                                                              | 浅色                                                 |
| `web.theme.dark`                   | dark                                                               | 深色                                                 |
| `web.vault.name`                   | vault name                                                         | 保险库名称                                           |
| `web.vault.admins`                 | admins                                                             | 管理员                                               |
| `web.vault.layout_model`           | layout model                                                       | 布局模型                                             |
| `web.vault.storage_model`          | storage model                                                      | 存储模型                                             |
| `web.read_only`                    | read-only                                                          | 只读                                                 |
| `web.owner`                        | Owner                                                              | 持有者                                               |
| `web.owner.all`                    | all                                                                | 全部                                                 |
| `web.owner.free`                   | free                                                               | 无人持有                                             |
| `web.kind`                         | Kind                                                               | 类型                                                 |
| `web.kind.file`                    | file                                                               | 文件                                                 |
| `web.kind.tree`                    | tree                                                               | 树                                                   |
| `web.orphans`                      | Orphans:                                                           | 孤儿：                                               |
| `web.orphans.entries_without_path` | entries without a path: %{count}                                   | 没有路径的条目：%{count}                             |
| `web.orphans.paths_without_entry`  | paths without an entry: %{count}                                   | 没有条目的路径：%{count}                             |
| `web.col.path`                     | Path                                                               | 路径                                                 |
| `web.col.kind`                     | Kind                                                               | 类型                                                 |
| `web.col.owner`                    | Owner                                                              | 持有者                                               |
| `web.col.version`                  | Version                                                            | 版本                                                 |
| `web.col.uuid`                     | Uuid                                                               | UUID                                                 |
| `web.col.preference`               | Preference                                                         | 偏好                                                 |
| `web.col.description`              | Description                                                        | 说明                                                 |
| `web.col.number`                   | Number                                                             | 编号                                                 |
| `web.col.variant`                  | Variant                                                            | 变体                                                 |
| `web.col.creator`                  | Creator                                                            | 作者                                                 |
| `web.col.message`                  | Message                                                            | 消息                                                 |
| `web.col.base`                     | Base                                                               | 基线                                                 |
| `web.col.join`                     | Join                                                               | 合入                                                 |
| `web.col.storage`                  | Storage                                                            | 存储                                                 |
| `web.col.node`                     | Node                                                               | 节点                                                 |
| `web.col.entry`                    | Entry                                                              | 条目                                                 |
| `web.col.points_to`                | Points to                                                          | 指向                                                 |
| `web.col.size`                     | Size                                                               | 大小                                                 |
| `web.col.referenced_by`            | Referenced by                                                      | 被引用                                               |
| `web.col.entries`                  | Entries                                                            | 条目数                                               |
| `web.col.root_of`                  | Root of                                                            | 所属根                                               |
| `web.field.path`                   | Path                                                               | 路径                                                 |
| `web.field.uuid`                   | Uuid                                                               | UUID                                                 |
| `web.field.kind`                   | Kind                                                               | 类型                                                 |
| `web.field.owner`                  | Owner                                                              | 持有者                                               |
| `web.field.version`                | Version                                                            | 版本                                                 |
| `web.field.description`            | Description                                                        | 说明                                                 |
| `web.field.preference`             | Preference                                                         | 偏好                                                 |
| `web.field.content`                | Content                                                            | 内容                                                 |
| `web.versions.unjoined`            | Unjoined variants                                                  | 未合入变体                                           |
| `web.versions.based_on`            | Based on                                                           | 基于                                                 |
| `web.members.title`                | Members                                                            | 成员                                                 |
| `web.members.member`               | member                                                             | 成员                                                 |
| `web.members.free`                 | free                                                               | 无人持有                                             |
| `web.members.no_holder`            | no holder                                                          | 无人持有                                             |
| `web.members.entries`              | %{count} entries                                                   | %{count} 个条目                                      |
| `web.index.title`                  | Index                                                              | 索引                                                 |
| `web.index.versions`               | Versions                                                           | 版本                                                 |
| `web.index.variants`               | Variants                                                           | 变体                                                 |
| `web.index.creators`               | String (Creator)                                                   | 字符串（作者）                                       |
| `web.index.messages`               | String (Message)                                                   | 字符串（消息）                                       |
| `web.index.storage`                | Storage                                                            | 存储                                                 |
| `web.index.trees`                  | Tree nodes                                                         | 树节点                                               |
| `web.index.variant_count`          | Variants                                                           | 变体数                                               |
| `web.index.summary`                | %{count} objects                                                   | %{count} 个对象                                      |
| `web.err.namespace`                | `%{namespace}` is not a namespace this daemon serves               | `%{namespace}` 不是本守护进程服务的命名空间          |
| `web.err.vault`                    | The Vault at %{path} could not be read                             | 无法读取位于 %{path} 的保险库                        |
| `web.err.layout`                   | The Layout could not be read                                       | 无法读取布局                                         |
| `web.err.entry`                    | The entry %{uuid} is not in the Layout                             | 条目 %{uuid} 不在布局中                              |
| `web.err.not_found`                | Not found                                                          | 未找到                                               |
| `web.err.not_found_help`           | The request named no page this daemon serves                       | 该请求没有指向本守护进程提供的页面                   |
| `web.err.port`                     | The web port %{port} is not one this daemon can listen on          | web 端口 %{port} 不是本守护进程可以监听的端口        |
| `web.err.port_taken`               | The web port %{port} is already taken                              | web 端口 %{port} 已被占用                            |
| `web.err.port_help`                | Please choose another `web-http-port` or stop the program using it | 请选择另一个 `web-http-port`，或停止占用该端口的程序 |
| `web.err.css`                      | The CSS file at %{path} could not be read                          | 无法读取位于 %{path} 的 CSS 文件                     |
| `web.err.css_help`                 | Please check `--css` or `web-style-override`                       | 请检查 `--css` 或 `web-style-override`               |
| `web.err.css_needs_web`            | `--css` needs `--web`                                              | `--css` 需要 `--web`                                 |
| `web.err.css_needs_web_help`       | Please add `--web` or remove `--css`                               | 请加上 `--web`，或去掉 `--css`                       |
| `web.err.both_flags`               | `--web` and `--no-web` cannot be used together                     | `--web` 与 `--no-web` 不能同时使用                   |
| `web.err.both_flags_help`          | Please name one of them                                            | 请只给出其中一个                                     |
| `web.err.style`                    | `%{style}` is not a web style                                      | `%{style}` 不是 web 样式                             |
| `web.err.style_help`               | Please use `default`, `drafting` or `retro`                        | 请使用 `default`、`drafting` 或 `retro`              |
| `cfg.kind_integer`                 | an integer from %{minimum} to %{maximum}                           | %{minimum} 到 %{maximum} 的整数                      |
| `cfg.kind_decimal`                 | a decimal number from %{minimum} to %{maximum}                     | %{minimum} 到 %{maximum} 的小数                      |
| `cfg.kind_string`                  | a string                                                           | 字符串                                               |

## Verification

按顺序跑：

1. `cargo ci fmt`
2. `cargo ci fmt-check`
3. `cargo ci i18n`
4. `cargo ci test`
5. `cargo ci clippy`
6. `cargo ci doc`
7. `cargo ci generated`
8. `cargo ci integration-test`
9. `cargo dev daemon-gui`，然后手工检查 Windows 偏好页

全量 gate 是 `cargo ci check`，提交前跑一次。`cargo ci dotnet-lint` 与 `cargo ci dotnet-check` 不走：这次没有 C# 改动。daemon GUI 的 C 代码在 S1b 里改，`cargo dev daemon-gui` 负责编译。

实现完成后跑 `cargo dev export-cli`，把 `rola-daemon` 放进 `build/bin`，供手工检查。

## Out of scope

- 认证、TLS、局域网暴露。
- `?raw` 与任何内容字节下载。
- 自由文本搜索，搜索表单不进入生产页面。
- 嵌套 Vault 的合成视图。
- `--web-port` 运行参数。
- 列表分页与版本号缓存。
- 存储对象的大小、分块与 manifest 展开。
- 写操作，包括 hold、giveup、sync、path move。
- 草稿里的 `draft style` 预览按钮。
- daemon GUI 的窗口布局重排。GUI 只加 kind 对应的控件，不改页面结构。

## Revisions

| Date       | Base    | What changed                                                                                                                  |
| ---------- | ------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-02 | 4eb50fd | S1 扩展到 schema 元数据与 C header，新增 S1b 让两个 daemon GUI 支持数字、文本、文件与目录控件                                 |
| 2026-12-02 | 4eb50fd | S2 到 S4 完成；S6 先以内嵌 CSS 和手写转义 HTML 落地，askama 模板留到 S5/S6 收尾                                               |
| 2026-12-02 | 4eb50fd | S5 到 S11 完成；页面由 `web/page.rs` 手写并集中转义，不引入模板；标题映射按草稿落地；字符串新增机器表、单复数与按语言拼句的键 |

## Open questions
