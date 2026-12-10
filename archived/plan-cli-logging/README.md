---
base-commit: 62a7d87
date: 2026-12-07
work-on: wip/cli-logging
---

# CLI 运行时日志：`EnvLoggerSetup` 与分级日志点

## Goal

`rola` 在 stderr 上多一路运行时诊断：共享 setup 里的 `EnvLoggerSetup` 用 `log` 门面加 `env_logger` 启动它，`RUST_LOG` 选级别，默认 `warn`，`--no-log` 关闭它。`EnvLoggerSetup` 排在颜色初始化之后，日志行的级别词按等级着色：`ERROR` 红、`WARN` 黄、`INFO` 白、`DEBUG` 灰、`TRACE` 青；`--no-color` 和没有调色板的主题写纯文本。终端进度条运行时，日志行先让进度条让位，写完再重绘，进度条始终留在日志下方。日志点按级别分开：`warn` 记录被吞掉的可恢复失败，`info` 记录一次操作的摘要，`debug` 记录运行做的决定，`trace` 记录逐项细节。stdout 契约、进度条的画法和 `--json` 的 stdout 输出都不变；日志文本是英文开发者诊断，不进 i18n。

## Decisions

| Decision | Value                                                                                | Why                                                                                                                                    |
| -------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| 后端     | `log` `0.4.34` 加 `env_logger` `0.11.12`，`default-features = false`                 | 用户指定 `EnvLoggerSetup`；不启用 `auto-color`、`humantime` 和 `regex`，不进 `anstream`、`jiff` 和 `regex`；级别颜色用已有的 `colored` |
| 位置     | `app/cli/setups/src/logging.rs`，在 `RorolalaSetup` 里排在 `ColorizeSetup` 之后      | 日志要先读这次运行的颜色决定；`ColorizeSetup` 把 `--no-color` 和主题定下来，日志才知道要不要着色                                       |
| 关闭条件 | 只认 `--no-log`                                                                      | 用户要求本轮只考虑 `--no-log`；不再读 mingling 的 quiet 状态                                                                           |
| 开关拼写 | 只有 `--no-log`，不给短名                                                            | 用户给出拼写；短名会占用一个新的字母，本轮不需要                                                                                       |
| quiet    | 不接                                                                                 | `--quiet` 继续只管渲染和错误输出，日志仍按 `RUST_LOG` 和默认 `warn` 输出                                                               |
| 默认级别 | `warn`，`RUST_LOG` 覆盖                                                              | 正常运行不添噪声；`info` 默认会把网络和存储日志混进进度条和 JSONL                                                                      |
| 输出     | stderr，`LEVEL target: message`，无时间戳                                            | CLI 可读；`default-features = false` 不带时间戳                                                                                        |
| 颜色     | 级别词着色：`ERROR` 红、`WARN` 黄、`INFO` 白、`DEBUG` 灰、`TRACE` 青；其余文字不着色 | 严重程度一眼可辨；`--no-color`、`Text` 和 `DesktopFriendly` 主题写纯文本                                                               |
| 进度条   | 日志行先清掉进度条，写完再重绘；进度条始终在日志行下方                               | stderr 只有一个光标，直接写会叠在条上；`MultiProgress::suspend` 是 indicatif 提供的让位方式                                            |
| 日志路由 | `setups::logging` 持有一个进程级 sink；`Reporting` 启动终端进度时装上，结束后卸下    | 日志器在 `setups`，进度条在 `rola`，两者只能在一个共享写入口碰头                                                                       |
| 级别分工 | `warn` 可恢复异常，`info` 操作摘要，`debug` 决策，`trace` 逐项；不用 `error!`        | 失败已有 renderer，`error!` 会重复同一件事；颜色表仍写全五级，`ERROR` 只在依赖库记录时出现                                             |
| 文本     | 英文开发者诊断，不进 i18n                                                            | `modules/` 的 crate 够不到 `rola` 的 i18n 目录；日志是 opt-in 诊断，不是 stdout 契约                                                   |
| 范围     | 只改 `rola`，即只进 `RorolalaSetup`                                                  | `rola-daemon` 和 `git-rola` 不在这轮；面积小，先验证形态                                                                               |
| 测试卫生 | `utils/sandbox` 的 `command()` 清掉 `RUST_LOG`                                       | 集成测试不能继承开发机的日志级别                                                                                                       |
| 文档     | `rola.yml` 的 usage 行、`book/app/cli/output.md`、两个 README                        | 新标志要出现在帮助里；book 是用户读的输出说明                                                                                          |

官方仓库没有覆盖运行时日志的 issue：`gh issue list --repo rorolala-vcs/rorolala-vcs --search "log"`、`"logging"`、`"verbose"` 都为空。

日志不记录私钥、令牌、账户密码或请求体。可记录的是 Vault 名、路径、动作 ID、键的数量和结果。

颜色跟着程序的全局颜色决定走，和其余输出一样由 `colored` 判断，所以 `stdout` 被重定向时日志也写纯文本。`--no-log` 只关日志，不关现有的警告、进度和失败。

工作树在 `62a7d87` 干净，retrack 的结果措辞已提交。本计划不动命令行现有的任何打印。

直接打印的现状见 `todo/audit-cli-prints/AUDIT-2026-12-07-043039.md`，下面 `## Audit of direct prints` 说明它和日志点的关系。

## Audit of direct prints

`todo/audit-cli-prints/AUDIT-2026-12-07-043039.md` 记录了 `app/cli` 下每一处直接 `println!` 和 `eprintln!`，基线 `62a7d87`：运行时 87 处，stdout 30 处，stderr 57 处。本计划按这五条接住审计结果。

- **日志点不替换现有输出。** S4 的 `warn!` 位置在 `src/fetch.rs` 和 `app/cli/rola/src/fetch.rs`，审计在对应文件里没有找到任何直接打印，所以日志补的是现在完全静默的失败，不会把同一件事说两遍。
- **用户可见的 stderr 保持原样。** `rola` 的 25 处和 `setups` 的 3 处直接 `eprintln!` 是翻译过的警告、确认、帮助和失败，属于命令行契约的一部分。本计划不把它们改成 `warn!`，`--no-log` 也不静默它们；日志是另一条英文诊断通道。
- **渲染路径继续走缓冲。** `r_println!` 和 `r_eprintln!` 写进 `RenderResult`，`PagerSetup` 分页这份缓冲。新的日志行由 `env_logger` 直接写 stderr，不进缓冲，因此不会被分页；终端进度运行时，日志先经 `MultiProgress::suspend` 清掉进度条，写完再重绘，所以日志行在进度条上方。
- **审计的 Medium 发现单独修。** `cmd_tweak.rs:108`、`cmd_collapse.rs:67`、`cmd_cut.rs:68` 的帮助用直接 `eprintln!`，绕过了帮助缓冲和分页。修它要改帮助的写出方式，超出本计划“任何 stdout 输出不变”的边界，留给后续修复。
- **范围得到确认。** `rola-daemon` 只注册 `RorolalaDefaultSetup`（`app/cli/rola-daemon/src/main.rs:63`），`RorolalaSetup` 只由 `rola` 使用（`app/cli/rola/src/main.rs:119`），所以把 `EnvLoggerSetup` 放进 `RorolalaSetup` 不会波及 `rola-daemon`。

## Steps

### S1. 加 `log` 和 `env_logger`，实现 `EnvLoggerSetup`

- **Files**: `Cargo.toml:69`（`[workspace.dependencies]`）、`Cargo.toml:285`（根包 `[dependencies]`）、`app/cli/setups/Cargo.toml:6`、`app/cli/setups/src/logging.rs`（新）、`app/cli/setups/src/lib.rs:15`、`app/cli/rola/Cargo.toml`、`modules/daemon/Cargo.toml`
- **Change**:
    - 在 `[workspace.dependencies]` 加：
        ```toml
        # Runtime diagnostics. `env_logger` reads `RUST_LOG`; the default features are left off so
        # no regex or time stack joins the graph. Level colours come from `colored`, through the
        # theme crate, so `--no-color` and the chosen theme apply to logs as they do to the rest.
        env_logger = { version = "0.11.12", default-features = false }
        log = "0.4.34"
        ```
    - 根包 `[dependencies]` 加 `log.workspace = true`，供 `src/fetch.rs` 和 `src/write/sync.rs` 使用。
    - `app/cli/setups/Cargo.toml` 加 `env_logger.workspace = true` 和 `log.workspace = true`。
    - `app/cli/rola/Cargo.toml` 加 `log.workspace = true`，供 `main.rs`、`external.rs`、`pager.rs`、`progress.rs` 使用。
    - `modules/daemon/Cargo.toml` 加 `log.workspace = true`，供 `action.rs` 使用。
    - 新建 `app/cli/setups/src/logging.rs`：
        ```rust
        use std::io::Write as _;
        use std::sync::{Arc, Mutex, PoisonError, Weak};

        use env_logger::{Builder, Env};
        use mingling::{
            ProgramCollect,
            macros::arg,
            picker::{PickerArg, PickerHelper, value::Flag},
            setup::ProgramSetup,
        };
        use rorolala_utils_cli_theme::{Colorize as _, ThemeChoice, is_enabled, theme_choice};

        /// The global flag that turns runtime diagnostics off.
        pub const GLOBAL_FLAG_NO_LOG: PickerArg<'static, Flag> = arg![no_log: Flag];

        /// A place a formatted log line is handed to.
        type SinkFn = dyn Fn(&str) + Send + Sync;
        type Sink = Arc<SinkFn>;
        type WeakSink = Weak<SinkFn>;

        /// The route log lines take, when a run has one to offer.
        static SINK: Mutex<Option<Sink>> = Mutex::new(None);

        /// Hands every formatted log line to `sink` until the returned guard is dropped.
        #[must_use]
        pub fn route_logs(sink: impl Fn(&str) + Send + Sync + 'static) -> LogRoute {
            let sink: Sink = Arc::new(sink);
            *lock() = Some(Arc::clone(&sink));

            LogRoute {
                sink: Arc::downgrade(&sink),
            }
        }

        /// Undoes the route it installed when it goes, unless a later route replaced it.
        pub struct LogRoute {
            /// The sink this route installed, held weakly so the guard can tell it from a later one.
            sink: WeakSink,
        }

        impl Drop for LogRoute {
            fn drop(&mut self) {
                let Some(route) = self.sink.upgrade() else {
                    return;
                };
                let mut held = lock();

                if held
                    .as_ref()
                    .is_some_and(|current| Arc::ptr_eq(current, &route))
                {
                    *held = None;
                }
            }
        }

        /// The route, recovered if a panic while it was held left the mutex poisoned.
        fn lock() -> std::sync::MutexGuard<'static, Option<Sink>> {
            SINK.lock().unwrap_or_else(PoisonError::into_inner)
        }

        /// Writes one formatted line where the run said its log lines go.
        fn write_line(line: &str) {
            let sink = lock().as_ref().map(Arc::clone);

            if let Some(sink) = sink {
                sink(line);

                return;
            }

            let mut stderr = std::io::stderr().lock();
            let _ = stderr.write_all(line.as_bytes());
            let _ = stderr.flush();
        }

        /// Starts runtime diagnostics unless `--no-log` asked for none.
        pub struct EnvLoggerSetup;

        impl<ThisProgram> ProgramSetup<ThisProgram> for EnvLoggerSetup
        where
            ThisProgram: ProgramCollect<Enum = ThisProgram>,
        {
            fn setup(self, program: &mut mingling::Program<ThisProgram>) {
                let no_log =
                    matches!(program.pick_argument(&GLOBAL_FLAG_NO_LOG), Some(Flag::Active));

                if no_log {
                    // The run asked for silence, so a logger a host set is silenced too.
                    log::set_max_level(log::LevelFilter::Off);

                    return;
                }

                // The colour decision is settled before this setup runs, so it is read once here
                // rather than for every line.
                let painted = is_enabled()
                    && !matches!(
                        theme_choice(),
                        ThemeChoice::Text | ThemeChoice::DesktopFriendly
                    );

                Builder::from_env(Env::default().default_filter_or("warn"))
                    .format(move |_buffer, record| {
                        let line = format!(
                            "{} {}: {}\n",
                            level_word(record.level(), painted),
                            record.target(),
                            record.args()
                        );
                        write_line(&line);

                        Ok(())
                    })
                    // A logger a host embedding the program already set is left in place.
                    .try_init()
                    .ok();
            }
        }

        /// The level as a log line writes it, in the colour of that level.
        fn level_word(level: log::Level, painted: bool) -> String {
            let word = level.as_str();

            if !painted {
                return word.to_owned();
            }

            let drawn = match level {
                log::Level::Error => word.red(),
                log::Level::Warn => word.yellow(),
                log::Level::Info => word.white(),
                log::Level::Debug => word.bright_black(),
                log::Level::Trace => word.cyan(),
            };

            drawn.to_string()
        }
        ```
    - `app/cli/setups/src/lib.rs` 加 `mod logging;` 和 `pub use logging::*;`，并在 `RorolalaSetup::setup` 的 `program.with_setup(ColorizeSetup);` 之后、`program.with_setup(ProgressSetup);` 之前加 `program.with_setup(EnvLoggerSetup);`。`RorolalaSetup` 的文档补一句：日志排在颜色之后，颜色和主题先定下来，日志行才知道要不要着色。
    - `--no-log` 是全局标志，任何命令都不声明它；`EnvLoggerSetup` 在命令之前把它取走，和 `--vault`、`--force` 一样。
    - `EnvLoggerSetup` 在 `setup` 里读一次 `is_enabled()` 和 `theme_choice()`，结果交给格式闭包；所以 `ColorizeSetup` 必须排在它前面。`level_word` 的映射写全五级；本轮没有 `error!` 调用点，`ERROR` 只在依赖库记录时出现。
    - `logging.rs` 同时给出进程级写入口：`route_logs` 装上 sink 并返回 `LogRoute`，`write_line` 逐行交给当前 sink，没有 sink 时直接写 stderr。格式闭包用 `format!` 拼好一行后交给 `write_line`，不再直接写 `buffer`。`LogRoute` 只卸下自己装的那条路由，后装的不会被先装的 drop 清掉。
    - `logging.rs` 的 `#[cfg(test)]` 加一个路由测试：装两条路由，先装的那条 drop 后后装的一条仍收到，最后一条 drop 后 `lock().is_none()`。
- **Verify**: `cargo check -p rorolala-cli-setups -p rola -p librorolala -p rorolala-daemon`; `cargo test -p rorolala-cli-setups`; `cargo ci clippy`
- **Status**: done 2026-12-07

### S2. 让日志行写在进度条上方

- **Files**: `app/cli/rola/src/progress.rs:110`（`Reporting`）、`app/cli/rola/src/progress.rs:129`（`after`）、`app/cli/rola/src/progress.rs:165`（`finish`）、`app/cli/rola/src/progress.rs:226`（`Terminal::new`）、`app/cli/setups/src/logging.rs`（S1 的 `route_logs`）
- **Change**:
    - `progress.rs` 的 `rorolala_cli_setups` 导入加 `LogRoute, route_logs`；`std::io::Write` 已经导入。
    - `Reporting` 加 `route: Option<LogRoute>`；`No` 分支返回 `route: None`。
    - `after` 的终端分支先建 `MultiProgress::with_draw_target(ProgressDrawTarget::hidden())`，把 clone 交给 `route_logs`；sink 里用 `bars.suspend` 包住写 stderr 的闭包。`Jsonl` 分支返回 `(Watcher::Records, None)`。
        ```rust
        let bars = MultiProgress::with_draw_target(ProgressDrawTarget::hidden());
        let route = route_logs({
            let bars = bars.clone();
            move |line| {
                bars.suspend(|| {
                    let mut stderr = std::io::stderr().lock();
                    let _ = stderr.write_all(line.as_bytes());
                    let _ = stderr.flush();
                });
            }
        });

        (Watcher::Terminal(Terminal::new(delay, bars)), Some(route))
        ```
    - `MultiProgress::suspend` 先清掉进度条，执行闭包写日志行，再把进度条重绘在下面；`draw target` 还是隐藏的时候闭包也执行，所以前两秒的日志不会丢。
    - 每行日志都会清一次条、重绘一次；`trace` 打开时这项开销由用户选择承担，默认 `warn` 不会触发。
    - 日志点不能放在 indicatif 的绘制回调里：`suspend` 会再取同一把锁。本轮加的 `trace!` 在 `take` 入口，`debug!` 在 `after` 里，都不在绘制回调里。
    - `Terminal::new(delay)` 改成 `Terminal::new(delay, bars)`，不再自己建 `MultiProgress`；文档说明 `bars` 由 `Reporting` 建好，日志路由和它共享同一个 `MultiProgress`。
    - `finish` 解构 `route`，先 `drop(progress)`、`watching.join()`，最后 `drop(route)`；最后一次重绘之后日志才回到普通 stderr。
        ```rust
        pub fn finish(self) {
            let Self {
                progress,
                watching,
                route,
            } = self;
            drop(progress);

            if let Some(watching) = watching {
                let _ = watching.join();
            }

            drop(route);
        }
        ```
    - 同一时刻只有一个终端进度 reporter；`LogRoute` 的弱引用保证先结束的 reporter 不会清掉后装的 route。`Jsonl` 不建 route，记录和日志仍各写一行。`Reporting` 的文档补一句：终端进度期间日志行交给进度条让位，结束后交还 stderr。
- **Verify**: `cargo check -p rola`；`cargo test -p rola`；`cargo ci clippy`；手动 `RUST_LOG=rola=debug rola ...` 跑一个超过两秒的搬运或重建，日志行在进度条上方，进度条在日志后重绘
- **Status**: done 2026-12-07

### S3. 把 `--no-log` 写进帮助和文档

- **Files**: `app/cli/rola/i18n/rola.yml:21`、`app/cli/rola/i18n/rola.yml:81`、`book/app/cli/output.md:88`、`app/cli/setups/README.md:5`、`app/cli/setups/README.md:9`、`app/cli/rola/README.md:9`
- **Change**:
    - `rola.yml` 的 `en` 和 `zh-CN` 两行全局用法都改成：
        ```
        "    [--offline] [--force] [--no-pager] [--no-log]"
        ```
    - `book/app/cli/output.md` 在 `## JSON Lines` 之后、`## Templates` 之前加一节：

        ````markdown
        ## Logs

        A run writes runtime diagnostics to standard error. The default level is `warn`; `RUST_LOG` selects another level or a level for one target. `--no-log` silences the diagnostics.

        ```sh
        RUST_LOG=rola::network=debug rola fetch
        rola sync --no-log
        ```

        A line is `LEVEL target: message`. The level word is coloured for a terminal: `ERROR` red, `WARN` yellow, `INFO` white, `DEBUG` gray, `TRACE` cyan. `--no-color`, the `text` theme and the desktop-friendly theme write it plain. The target names the part of the run that spoke, as in `rola::network` or `rola::sync`.

        While a terminal progress bar is drawn, a log line is written above it and the bar is redrawn below, so the bar never covers a log line.

        Logs never reach standard output. A run that reads progress as JSON lines on standard error passes `--no-log`, since a log line there is not a record.
        ````

    - `app/cli/setups/README.md` 的 Introduction 把 “language, colour, progress, format, pager and concurrency” 改成 “language, colour, progress, logging, format, pager and concurrency”；Boundary 的 setup 清单加 `EnvLoggerSetup`。
    - `app/cli/rola/README.md` 的 Boundary 最后一句改成 “Results go to stdout while progress, logs and failures go to stderr.”
- **Verify**: `cargo ci i18n`; `python .agents/skills/write-documents/scripts/check_symbols.py book/app/cli/output.md app/cli/setups/README.md app/cli/rola/README.md app/cli/rola/i18n/rola.yml`; `cargo dev export-book`
- **Status**: done 2026-12-07

### S4. 用 `warn!` 记录被吞掉的可恢复失败

- **Files**: `src/fetch.rs:359`（`missing`）、`src/fetch.rs:372`（`ask`）、`src/fetch.rs:419`（`carry`）、`app/cli/rola/src/fetch.rs:12`（`primary`）、`app/cli/rola/src/fetch.rs:34`（`candidates`）
- **Change**:
    - `src/fetch.rs` 顶部加 `use log::warn;`。
    - `missing` 的 `let Ok(presence) = ... else { return keys.to_vec(); }` 改成 `match`，错误分支先 `warn!(target: "rola::network", "cannot read the store: {error}")` 再返回 `keys.to_vec()`。
    - `ask` 的 `listing.map_or_else(|_| HashSet::new(), ...)` 改成 `match`，错误分支 `warn!(target: "rola::network", "cannot list the Vault {}: {error}", self.candidates[index].name)`，再返回 `HashSet::new()`。
    - `carry` 的 `let _ = self.exchange(&address, &tokens);` 改成 `if let Err(error) = ... { warn!(target: "rola::network", "cannot bring content from {}: {error}", self.candidates[index].name); }`。
    - `app/cli/rola/src/fetch.rs` 顶部加 `use log::warn;`。
    - `primary` 的 `remote.vault_or_default(tracked).ok()?` 改成 `match`，错误分支 `warn!(target: "rola::network", "the tracked Vault {tracked} has no address: {error}")`，再 `return None`。
    - `candidates` 的 `let Ok(address) = ... else { continue; }` 改成 `match`，错误分支 `warn!(target: "rola::network", "skipping the bound Vault {name}: {error}")`，再 `continue`。
    - 错误类型若不实现 `Display`，把 `{error}` 换成 `{error:?}`。
- **Verify**: `cargo check -p librorolala -p rola`; `cargo test -p librorolala`; `cargo test -p rola`
- **Status**: done 2026-12-07

### S5. 用 `info!` 记录操作摘要

- **Files**: `app/cli/rola/src/main.rs:130`、`modules/daemon/src/action.rs:146`（`exchange`）、`src/write/sync.rs:232`（`plan`）、`src/write/bring.rs:219`（`BringRequest::run`）
- **Change**:
    - `app/cli/rola/src/main.rs` 顶部加 `use log::info;`；在 `program.with_setup(EditorSetup);` 之后、版本 hook 之前加：
        ```rust
        info!(target: "rola", "rola {} starting", env!("CARGO_PKG_VERSION"));
        ```
    - `modules/daemon/src/action.rs` 顶部加 `use log::info;`；`exchange` 在 `let address = VaultAddress::parse(&target)...` 之后加 `info!(target: "rola::network", "action {} to {}", A::ID, target);`，在 `session.run().await` 的成功分支加 `info!(target: "rola::network", "action {} to {} finished", A::ID, target);`。
    - `src/write/sync.rs` 顶部加 `use log::info;`；`plan` 在构造 `Plan` 之前加 `info!(target: "rola::sync", "planned {} entries, {} up to date", entries.len(), up_to_date);`。
    - `src/write/bring.rs` 顶部加 `use log::info;`；`BringRequest::run` 在 `Ok(outcome)` 之前加 `info!(target: "rola::bring", "brought {} entries, {} failed", outcome.entries.len(), outcome.failed.len());`。
- **Verify**: `cargo check -p rola -p rorolala-daemon -p librorolala`; `cargo test -p librorolala`
- **Status**: done 2026-12-07

### S6. 用 `debug!` 记录运行做的决定

- **Files**: `app/cli/rola/src/main.rs:137`（版本 hook）、`app/cli/rola/src/external.rs:51`（`hook`）、`app/cli/rola/src/pager.rs:148`（`page`）、`app/cli/rola/src/progress.rs:129`（`Reporting::after`）、`src/fetch.rs:96`（`Sources::new`）、`src/fetch.rs:157`（`bring`）
- **Change**:
    - `app/cli/rola/src/main.rs` 顶部加 `use log::debug;`；`on_pre_dispatch` 的第一行加：
        ```rust
        debug!(
            target: "rola",
            "dispatching {:?} with {} arguments",
            info.arguments.first(),
            info.arguments.len().saturating_sub(1)
        );
        ```
    - `app/cli/rola/src/external.rs` 顶部加 `use log::debug;`；`hook` 里 `named` 返回 `Some` 之后加 `debug!(target: "rola::external", "handing the run over to {}", program.display());`。
    - `app/cli/rola/src/pager.rs` 顶部加 `use log::debug;`；`page` 的四个出口各加一行：不是终端、答案放得下、外部 pager 没接住、内置 pager 没接住。
    - `app/cli/rola/src/progress.rs` 顶部加 `use log::debug;`；`Reporting::after` 在 `No` 分支加 `debug!(target: "rola::progress", "progress is off");`，在选 watcher 之前加 `debug!(target: "rola::progress", "watching progress as {setting:?}");`。
    - `src/fetch.rs` 顶部加 `use log::debug;`；`Sources::new` 在候选收集后加 `debug!(target: "rola::network", "{} candidates, offline: {offline}", candidates.len());`；`bring` 的 `while` 里在有选择时记录候选名和键数，无选择时记录剩余键数。
- **Verify**: `cargo check -p rola -p librorolala`; `cargo test -p rola`
- **Status**: done 2026-12-07

### S7. 用 `trace!` 记录逐项细节

- **Files**: `src/write/sync.rs:318`（`local_entries`）、`src/fetch.rs:419`（`carry`）、`app/cli/rola/src/progress.rs:190`（`Watcher::watch`）、`app/cli/rola/src/progress.rs:272`（`Terminal::take`）
- **Change**:
    - `src/write/sync.rs` 顶部加 `use log::trace;`；`local_entries` 在 `kind` 最终确定后、`UpToDate` 分支之前加：
        ```rust
        trace!(
            target: "rola::sync",
            "{}: {} at {}",
            id,
            kind.word(),
            local_path.as_ref().map_or("-", |path| path.as_str())
        );
        ```
    - `src/fetch.rs` 顶部加 `use log::trace;`；`carry` 在 `exchange` 之前加 `trace!(target: "rola::network", "asking {} for {} keys", address, tokens.len());`。
    - `app/cli/rola/src/progress.rs` 顶部加 `use log::trace;`；`Watcher::watch` 的 `Records` 分支在 `Self::write_record(&signal);` 之前加 `trace!(target: "rola::progress", "{signal:?}");`；`Terminal::take` 的第一行加同一行。
- **Verify**: `cargo check -p rola -p librorolala`; `cargo test -p rola`
- **Status**: done 2026-12-07

### S8. 让测试不继承 `RUST_LOG`，并加运行时日志检查

- **Files**: `utils/sandbox/src/lib.rs:37`（`command`）、`tests/cli/src/main.rs:107`（调用）、`tests/cli/src/main.rs:200` 之后（新函数）
- **Change**:
    - `utils/sandbox/src/lib.rs::command` 改成先 `let mut command = Command::new(bin_dir().join(program));`，再 `command.env_remove("RUST_LOG");`，再返回 `command`。注释说明：开发机设的级别不是检查要断言的东西。
    - `tests/cli/src/main.rs` 在 `identity(&rola, &empty, &mut checked);` 之后加 `runtime_logs(&rola, &empty, &mut checked);`。
    - 新增 `fn runtime_logs(rola: &Rola, dir: &Path, checked: &mut Checked)`，放在 `identity` 之后。它做六件事：
        - `RUST_LOG=rola=debug` 跑 `--version`：`DEBUG rola` 出现在 stderr，stdout 仍有 `rola `，退出码 0。
        - `--no-log` 加 `RUST_LOG=rola=debug` 跑 `--version`：stderr 不含 `DEBUG rola`。
        - `RUST_LOG=rola=info` 跑 `--version`：stderr 含 `INFO rola`，不含 `DEBUG rola`。
        - 不带 `RUST_LOG` 跑 `--version`：stderr 不含 `DEBUG rola` 和 `INFO rola`。
        - 带 `CLICOLOR_FORCE=1`、`--theme-choice simple` 和 `RUST_LOG=rola=info` 跑 `--version`：stderr 含 `\u{1b}[37mINFO`。命令用 `rola.command(dir, ...)` 取到 `Command` 后 `.env(...)`，再 `.env_remove("NO_COLOR")` 和 `.env_remove("CLICOLOR")`，免得开发机上的变量改变结果。
        - 同样的环境再加 `--no-color`：stderr 不含 `\u{1b}[`，`INFO rola` 仍在。这条同时证明 `EnvLoggerSetup` 排在 `ColorizeSetup` 之后。
    - 每条检查用现有的 `checked.wants`、`checked.stderr_has`、`checked.stdout_has` 和 `said(&ran)`，不新增断言辅助。
- **Verify**: `cargo ci integration-test`
- **Status**: done 2026-12-07

### S9. 写 changelog，导出 CLI，清理工作树

- **Files**: `dev/CHANGELOG-DETAILS.md`（由 `cargo changelog` 写）、`build/bin`（由 `cargo dev export-cli` 写）
- **Change**:
    - 加载 `changelog-entry` skill，用 `cargo changelog` 加一条 `feat(cli): add runtime logs with level colours`，details 写明 `--no-log`、`RUST_LOG` 和进度条让位。
    - 跑 `cargo dev export-cli`，让本轮改动可以立刻手动验证。
    - 跑 `python dev/clean-up/clean-up-worktree.py`，清掉临时文件和空目录。
- **Verify**: `cargo dev export-cli` 退出码为 0；`git --no-pager status --short` 只剩计划内的文件
- **Status**: done 2026-12-07

## Verification

按顺序跑这次改动会碰到的 `cargo ci` 步骤：

1. `cargo ci fmt`，再 `cargo ci fmt-check`。
2. `cargo ci i18n`：`app/cli/rola/i18n/rola.yml` 改了 usage 行，没有新增 key，但仍要确认双语的键完整。
3. `cargo ci test`：`librorolala` 的 fetch 和 sync 测试；`rorolala-cli-setups` 的路由测试。
4. `cargo ci clippy`：新代码要过 `pedantic` 和 `nursery`，公开项要有文档。
5. `cargo ci doc`：`EnvLoggerSetup`、`GLOBAL_FLAG_NO_LOG`、`route_logs` 和 `LogRoute` 是公开项，`missing_docs` 会检查。
6. `cargo ci integration-test`：`tests/cli` 的 `runtime_logs`，包括颜色检查，和 `utils/sandbox` 的 `RUST_LOG` 清理。

进度条与日志的先后没有自动化测试：集成测试的 stderr 是管道，没有终端上的条。完成 S2 后手动跑 `RUST_LOG=rola=debug rola ...` 看日志在条上方、条在日志后重绘。

不跑的理由：

- `generated`：没有新增退出码，`src/exit_codes/explain.rs` 不变。
- `cpp-header`、`dotnet-lint`、`dotnet-check`：没有 C ABI 或 C# 改动。

完整 `cargo ci check` 由用户在提交前决定是否跑，20 到 30 分钟。

## Out of scope

- `rola-daemon`、`git-rola`、`rola-edit`、`rola-jj`、`rola-migrate` 的日志。
- `modules/storage`、`modules/layout`、`modules/vcs` 的逐对象日志。它们要各自加 `log` 依赖，这轮先不加。
- 日志文件、轮转、`--log-file`、`--log-level`。
- 把日志颜色映射到主题的 `Role` 调色板或按 target 着色。本轮只按级别着色。
- 日志文本的 i18n。
- JSONL 进度记录与日志行的交错。`Jsonl` 不是进度条，记录和日志都各自写一行 stderr；读记录的程序仍应加 `--no-log`。
- 把现有直接 `eprintln!` 的警告、确认和帮助接到进度路由。本轮只协调 `log` 行。
- 把 `--quiet` 接到日志。本轮只认 `--no-log`；`--quiet` 不改变日志级别，日志仍按 `RUST_LOG` 和默认 `warn` 输出。
- 任何 stdout 输出的变化。

## Revisions

| Date       | Base    | What changed                                                                                                                        |
| ---------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-07 | 62a7d87 | 关联直接打印审计 `todo/audit-cli-prints/AUDIT-2026-12-07-043039.md`，并把 base 从 `37ee390` 移到 `62a7d87`                          |
| 2026-12-07 | 62a7d87 | 按用户要求把 `EnvLoggerSetup` 移到 `ColorizeSetup` 之后，并给级别词加颜色：`ERROR` 红、`WARN` 黄、`INFO` 白、`DEBUG` 灰、`TRACE` 青 |
| 2026-12-07 | 62a7d87 | 按用户要求让日志与终端进度条协调：日志行经 `MultiProgress::suspend` 写在进度条上方，进度条随日志重绘                                |

## Open questions
