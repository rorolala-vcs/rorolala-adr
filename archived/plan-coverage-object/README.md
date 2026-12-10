---
base-commit: 88c5e0c
date: 2026-12-01
work-on: wip/coverage-object
---

# 用 `--object` 把 release cdylib 纳入覆盖率报告

## Goal

`cargo ci coverage` 现在只把 debug profile 的对象喂给 `llvm-cov`，集成阶段构建并在其中真实执行的 release 共享库被丢弃。改完后，当安装的 `cargo-llvm-cov` 支持 `report --object`（0.9.3 起）且本次构建留下了 `modules/` 代码所在的共享库时，报告会把它作为额外对象带入，让手写 C 导出的独立副本被计入；缺能力或文件时安静退化。

CI 同时恢复被注释的 Linux coverage job，固定 0.9.3，只上传 `coverage-report` 产物，不设任何覆盖率指标。用户对该 job 的原话： “恢复，但是请不要给他设立任何覆盖率指标，只作为报告html产物上传”。

目标是修复 `coverage-check` skill 记录的三份文件读数差异：`modules/workspace/src/ffi.rs`、`modules/vault/src/ffi.rs`、`modules/desktop-pty/src/pty.rs`。本轮不改任何用户可见命令、标志或文案。

## 背景与证据

- `dev/ci/src/task/coverage.rs:142-172` 的 `write_report` 连续三次调用 `cargo llvm-cov report`，`report()`（`:175-188`）从不传 `--release`，因此 v0.9.3 的 `src/report.rs` 中 `object_files` 只遍历 `target_dir/<profile_dir_name()>`，默认落在 `.cache/rs-target/debug`。
- 集成阶段在插桩环境里构建 release 产物：`dev/ci/src/task/integration_test.rs:78` 调 `build_programs`，`:83` 把 `ROLA_BIN_DIR` 设为 `workspace.release_dir()`；`tests/ffi-c/src/main.rs:330-334` 另以 `cargo build --release --all-features -p rororala-ffi` 构建共享库。两者都落在 `.cache/rs-target/release`（`.cargo/config.toml:2` 的 `target-dir`）。
- 共享库的包是 `rororala-ffi`，lib 名 `rororala`，`crate-type = ["cdylib","staticlib"]`（`app/ffi/Cargo.toml:2,12-13`），产物名由 `std::env::consts::DLL_PREFIX/DLL_SUFFIX` 拼出，正是 `tests/ffi-c/src/main.rs:39-43` 查找的 `librororala.so`、`librororala.dylib`、`rororala.dll`。
- `--object` 属于 `report`，可重复，原样追加到 `llvm-cov -object`（PR #508；v0.9.3 `src/report.rs` 的 `object_files`），0.9.3 已于 2026-12-03 发布，本机 `cargo llvm-cov -V` 已是 0.9.3。PR #508 的 `src/cli.rs` 解析会按空格或逗号拆分一个 `--object` 值，所以路径形态要避开空格。
- beta 工作树上的旧对象对照是负结果：旧 profdata 加旧 release DLL 只多出 `warning: 1 functions have mismatched data`，TOTAL 与三份文件的可见性都不变。对象必须与本次 profdata 同源，S2 的构建步骤就是为此。
- 审计记录：`todo/audit-cargo-llvm-cov/AUDIT-2026-12-04-162840.md` 与 `todo/audit-cargo-llvm-cov/AUDIT-2026-12-04-163418.md`。

## Decisions

| 决策             | 值                                                                                                | 依据                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 纳入的对象       | 只加集成阶段构建的 release 共享库                                                                 | 它是唯一执行手写 C 导出独立副本的产物；CLI 程序在 `app/`，被 IGNORE 过滤                   |
| 生效条件         | 用 `cargo llvm-cov report --help` 探测 `--object`，有才加                                         | 0.9.3 已发布并 pin；探测让旧版本安静退化                                                   |
| 对象同源         | 报告前在 coverage 环境里重新跑 `cargo build --release --all-features -p rororala-ffi`，失败则跳过 | 与 `tests/ffi-c` 的构建命令一致，cargo 缓存有效时就是空操作；避免 beta 实验中的 stale 对象 |
| 文件存在判断     | `Workspace::release_dir()` 拼平台文件名，`is_file()` 为真才加                                     | Windows 与 musl 上不存在该文件                                                             |
| 文件名来源       | `std::env::consts::DLL_PREFIX/DLL_SUFFIX` 加 `rororala`                                           | 与 `tests/ffi-c` 的查找一致，覆盖 `.so`、`.dylib`、`.dll`                                  |
| 接入位置         | 只在 `report()` 一处，三份报告（summary、lcov、html）共用                                         | 三者必须一致                                                                               |
| 路径形态         | 相对 workspace root，report 的当前目录设为 root；含空格或逗号则跳过并警告                         | PR #508 的解析按空格/逗号拆分；相对 `.cache/...` 不含空格                                  |
| 清理             | 不删除旧的 release 库                                                                             | 构建加 `is_file` 已能保证同源；删除会破坏用户已有的导出产物                                |
| 版本 pin         | skill、报错建议、CI 安装与缓存键全部改为 0.9.3                                                    | 审计 AD-001；0.9.3 才认识 `--object`                                                       |
| CI coverage job  | 恢复，保持 `continue-on-error: true`，只上传 `coverage-report`，不设任何覆盖率指标                | 用户决定：只作为报告 html 产物上传                                                         |
| CI 的 MUSL       | 不设 `MUSL` 环境                                                                                  | 该 job 必须跑 ffi-c；musl 没有 cdylib                                                      |
| release CLI 程序 | 本轮不加                                                                                          | 属 `app/`，被 IGNORE；与 debug 对象合并有二次计数风险                                      |
| 变更记录         | 不写 `CHANGELOG-DETAILS.md`                                                                       | 只动 `dev/` 工具与 CI，不是交付内容                                                        |

## Steps

### S1 升级 pin 并修正 `report` 的旧注释

- **文件**：`.agents/skills/coverage-check/SKILL.md:15`；`dev/ci/src/task/coverage.rs:108`、`:176`
- **改动**：
  - `SKILL.md:15` 的 `cargo install cargo-llvm-cov --version 0.8.7 --locked` 改为 `0.9.3`。
  - `coverage.rs:108` 的同类安装建议改为 `0.9.3`。
  - `coverage.rs:176` 的注释现在写 “`report` rejects `--workspace`”。0.9.x 接受该参数，改为：

    ```rust
    // `report` already collects every workspace member the manifest names, so `--workspace` would restate it.
    ```

    调用方仍不传该参数。

  - `SKILL.md:18` 的 “The version is pinned to what CI installs” 保留；S6 恢复 job 后这句话重新成立。
- **验证**：`git grep -n -e '0.8.7' -- .agents/skills/coverage-check dev/ci/src/task/coverage.rs` 无输出；`python .agents/skills/write-documents/scripts/check_symbols.py .agents/skills/coverage-check/SKILL.md`
- **状态**：done 2026-12-04

### S2 报告前在 coverage 环境里构建 release 共享库

- **文件**：`dev/ci/src/task/integration_test.rs:44`；`dev/ci/src/task/coverage.rs:61-93` 与新增 helper
- **改动**：
  - `integration_test.rs:44` 的 `fn is_musl` 改为 `pub(super) fn is_musl`，让 `coverage.rs` 复用；`coverage.rs` 增加 `use super::integration_test::is_musl;`。
  - 新增 `fn uses_release_library(workspace: &Workspace) -> bool`，返回 `!cfg!(windows) && !is_musl(workspace)`。
  - 新增 `fn build_release_library(workspace: &Workspace, environment: &[(&str, &OsStr)]) -> bool`：`uses_release_library` 为假时直接返回 `true`；否则用 `Tool::cargo().status_in(workspace.root(), environment, ["build", "--release", "--all-features", "-p", "rororala-ffi"])`，状态成功返回 `true`，失败打印 `warning: ...` 到 stderr 并返回 `false`。当前目录设为 workspace root，与 `tests/ffi-c` 的 `builds()` 一致。
  - `run_coverage` 在集成阶段之后、`write_report` 之前执行 `let _library_built = build_release_library(&workspace, &environment);`，先保持编译；S3 把它改名为 `library_built` 并传给 `write_report`。构建失败不改变 `test_failed` 与 `integration_failed`，报告仍然写出；只是不带 `--object`。
- **验证**：`cargo build --manifest-path dev/ci/Cargo.toml`
- **状态**：done 2026-12-04

### S3 在 `report()` 中按能力、同源与路径安全追加 `--object`

- **文件**：`dev/ci/src/task/coverage.rs:142-172`、`:175-188`，新增 helper
- **改动**：
  - 新增 `fn library_file_name() -> String`：`format!("{}rorolala{}", std::env::consts::DLL_PREFIX, std::env::consts::DLL_SUFFIX)`。
  - 新增 `fn release_library(workspace: &Workspace) -> Option<PathBuf>`：`uses_release_library` 为假返回 `None`；否则取 `workspace.release_dir().ok()?.join(library_file_name())`，`is_file()` 为真返回 `Some`。
  - 新增 `fn help_mentions_object(help: &str) -> bool`：`help.contains("--object")`。
  - 新增 `fn supports_object() -> bool`：`Tool::cargo().capture(["llvm-cov", "report", "--help"])`，从 stdout 与 stderr 读帮助，`capture` 报错返回 `false`。
  - 新增 `fn object_argument(root: &Path, library: &Path) -> Option<OsString>`：`library.strip_prefix(root).ok()?`；相对路径的 UTF-8 文本含空格或逗号时返回 `None`；否则返回相对路径的 `OsString`。
  - 新增 `fn report_objects(workspace: &Workspace, library_built: bool) -> Vec<OsString>`：`library_built` 假、`uses_release_library` 假或 `supports_object` 假时返回空；`release_library` 为 `None` 时返回空；`object_argument` 为 `None` 时打印 `warning: ...` 并返回空；否则返回 `["--object", 相对路径]`。
  - `write_report` 增加 `library_built: bool` 参数，计算一次 `let objects = report_objects(workspace, library_built);`，三次 `report` 都传入 `&objects`。
  - `report` 签名改为 `fn report(workspace: &Workspace, environment: &[(&str, &OsStr)], objects: &[OsString], extra: &[&OsStr]) -> Result<(), Error>`：在 `--ignore-filename-regex` 之后、`extra` 之前 `arguments.extend(objects.iter().cloned());`；用 `Tool::cargo().status_in(workspace.root(), environment, arguments)` 运行，`--manifest-path` 仍为绝对路径；状态非零时返回 `Error::Status { program: "cargo llvm-cov report".to_owned(), code: status.code().unwrap_or(1) }`。
  - 注释说明为何探测能力、为何先构建、为何只加共享库、为何用相对路径。
- **验证**：`cargo build --manifest-path dev/ci/Cargo.toml`
- **状态**：done 2026-12-04

### S4 为纯函数补单元测试

- **文件**：`dev/ci/src/task/coverage.rs` 的 `#[cfg(test)] mod tests`，放在现有 `parse_show_env` 测试旁
- **改动**：
  - `help_names_the_object_flag_only_when_present`：`help_mentions_object("  --object <PATH>\n")` 为真，`help_mentions_object("  --output-path <PATH>\n")` 为假。
  - `library_is_named_the_way_the_c_suite_looks_for_it`：`library_file_name()` 等于 `format!("{}rorolala{}", std::env::consts::DLL_PREFIX, std::env::consts::DLL_SUFFIX)`。
  - `object_is_relative_to_the_workspace_root`：在 `root` 下构造 `root/.cache/rs-target/release/<库名>`，断言 `object_argument` 返回相对路径。
  - `object_with_a_space_or_comma_is_refused`：同一路径加入空格或逗号，断言返回 `None`。
  - `object_outside_the_root_is_refused`：`root` 之外的路径返回 `None`。
  - `supports_object` 与 `release_library` 依赖命令与真实 workspace，不在单元测试里伪造；由 S7 的运行验证。
- **验证**：`cargo test --manifest-path dev/ci/Cargo.toml`
- **状态**：done 2026-12-04

### S5 更新 `coverage-check` skill 说明

- **文件**：`.agents/skills/coverage-check/SKILL.md` 的 `What it runs`（`:33-40`）与 `A trap: hand-written C exports`（`:62-79`）
- **改动**：
  - `What it runs` 增加一步：报告会问 `cargo llvm-cov report --help` 是否认识 `--object`；认识且集成阶段留下了 `librororala.so` 或 `librororala.dylib` 时，把它作为额外对象带入；Windows、musl 与旧版本上不加，流程不变。
  - `A trap` 补一句：报告带上 release 共享库时，这三份文件的 workspace 读数会包含 release 编译的独立副本；没有 `--object` 时，单 crate 运行仍是回退手段。保留现有 63-65 与 94-98 作为观察，不写成门槛或指标。
  - `CI measures on Linux` 与 `CI uploads` 两句在 S6 后重新成立；如文字仍准确就不改。
- **验证**：`python .agents/skills/write-documents/scripts/check_symbols.py .agents/skills/coverage-check/SKILL.md`
- **状态**：pending

### S6 恢复 Linux coverage job，只产出报告

- **文件**：`.github/workflows/ci.yml:361-419`
- **改动**：
  - 取消整段 `coverage` job 的注释，保留 `name: Coverage (linux)`、`needs: [fast-check, prewarm-linux]`、`runs-on: ubuntu-24.04`、`continue-on-error: true` 与现有 step 顺序。
  - 上方的注释改为：coverage 只产出报告产物，不是 gate；job 安装固定版本的 `cargo-llvm-cov` 并运行 `cargo ci coverage`，报告以 `coverage-report` 上传，不应用任何覆盖率阈值。
  - `:400` 的缓存键 `cargo-llvm-cov-0.8.7` 改为 `cargo-llvm-cov-0.9.3`；`:403` 的 `cargo install cargo-llvm-cov --version 0.8.7 --locked` 改为 `0.9.3`。
  - 不添加 `MUSL: "true"`；该 job 必须跑 ffi-c。保留 `if: always()` 与 `if-no-files-found: ignore` 的上传。
  - 不添加 `--fail-under-*`、Codecov、PR 评论或任何数值门槛；`cargo ci coverage` 本身没有阈值。
- **验证**：通读改后的 job；下一次 CI 的 `Coverage (linux)` 运行应上传 `coverage-report`。本地无法运行 GitHub Actions，CI 运行由用户执行并确认。
- **状态**：done 2026-12-04

### S7 Windows 回归与 Linux 实测

- **文件**：无（运行步骤）
- **改动**：
  - Windows：在仓库根运行 `cargo ci coverage`。`uses_release_library` 为假，不加 `--object`。2026-12-04 的运行因两个计划外原因失败，记录为环境问题：`PlinthHost.IntegrationTests` 的 `TreePanelTests.ADescriptionIsWrittenToTheTreesMark` 找不到 `.rola-tree/description`；`cargo llvm-cov report` 的自动对象列表超过 Windows 命令行上限（os error 206），而 Windows 上 `--object` 为空。这两条不归因于本改动。
  - glibc Linux：S6 的 CI job 是 S7 的验收环境；本地有 glibc Linux 时也可以运行 `cargo ci coverage`。读 `.cache/reports/coverage/lcov.info`：
    ```sh
    awk '/^SF:.*(workspace|vault|desktop-pty).*(ffi|pty)\.rs$/{f=1; print; next} f&&/^(LH|LF):/{print} f&&/^end_of_record/{f=0}' .cache/reports/coverage/lcov.info
    ```
    并打开 `html/index.html`。三份文件应包含 release 编译的独立副本；workspace 总量不应下降，同一文件不应被报告两次。记录数字到 PR 或本 plan，不添加门槛；若出现下降或重复，记录现象并另开后续修复，本轮不回退对象纳入（beta 实验已证明 stale 对象不会补数据，S2 保证同源）。
- **验证**：Linux CI 的 `coverage-report` 产物；Windows 的环境失败记录在上面。
- **状态**：pending

## Verification

改动只落在 `dev/ci`（它有自己的 workspace，见 `dev/ci/Cargo.toml:9`）与 `.agents`、CI 文档，`cargo ci check` 的步骤不覆盖 `dev/ci` 自身。按顺序手动跑：

- `cargo fmt --manifest-path dev/ci/Cargo.toml -- --check`
- `cargo build --manifest-path dev/ci/Cargo.toml`
- `cargo test --manifest-path dev/ci/Cargo.toml`
- `cargo clippy --manifest-path dev/ci/Cargo.toml --all-targets -- -D warnings`（crate 拒绝 pedantic 与 nursery，新代码须过）
- `python .agents/skills/write-documents/scripts/check_symbols.py .agents/skills/coverage-check/SKILL.md`
- S7 的 Windows 回归与 Linux 实测

`i18n`、`generated`、`integration-test`、`dotnet-*` 不涉及：没有新增用户可见文案、没有生成文件、没有动 FFI 表面或 C#。CI workflow 的语法由下一次 GitHub Actions 运行验证，本地没有 workflow linter。

## Out of scope

- 任何覆盖率阈值、`--fail-under-*`、Codecov 或 PR 评论。用户明确要求只上传报告产物。
- 把 release CLI 程序二进制作为对象加入：`app/` 被忽略，且与 debug 对象合并有二次计数风险。
- 修复 cargo-llvm-cov `--object` 的空格/逗号拆分（PR #508）。本 plan 用相对 root 的路径避开；未来上游修复后可以简化。
- `--include-examples`：仓库没有 examples 目标。
- 除 S7 的诊断数字外，不添加 `black_box`、`#[inline(never)]` 或拆分 wrapper；这些已经试过。
- `CHANGELOG-DETAILS.md`：只动 dev 工具与 CI。

## Revisions

| Date       | Base    | What changed                                                                                                                                                                                                                                                               |
| ---------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-01 | ef8bd4d | 初稿                                                                                                                                                                                                                                                                       |
| 2026-12-04 | 88c5e0c | 0.9.3 已发布；pin 升到 0.9.3；按用户决定恢复 CI coverage job（仅产物，无指标）；报告前构建 release 库保证同源；对象路径改为相对 root 以避开空格拆分；更新行号与审计证据；S7 的 Windows 失败记录为环境问题，验收改由 Linux CI；保留 tests/Cargo.lock 的 mingling 0.7.0 更新 |

## Open questions
