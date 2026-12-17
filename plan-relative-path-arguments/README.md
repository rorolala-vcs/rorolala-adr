---
base-commit: 239b7d9
date: 2026-12-17
work-on: fix/relative-path-arguments
---

# 让 CLI 路径参数保留开头的 `..`

## Goal

改动后，`rola` 的路径位置参数在进入命令前保持调用者写的原样，开头的 `..` 不再被 `arg-picker` 的 `PathBuf` picker 丢掉。`rola fs-ops mv`、`cp`、`rm`、`rola create`、`rola storage create` 和 `rola storage write-file` 都通过 rola 自己的 `String` 提取和 `PathBuf::from` 取得路径，再由命令现有的 `whole`、`absolute` 或 `normalize` 解析。`rola fs-ops mv ../sharp.svg ./sharp.svg` 读取父目录的 `sharp.svg`，`rola fs-ops rm ../sharp.svg` 删除父目录的条目而不是当前目录的同名文件。8 处 `arg![PathBuf]` 全部换成共享的 `path_arg::ARG_PATH`，并在定义处留下说明绕过内容与移除条件的 `// WORKAROUND:` 注释。上游 `just_fmt` 和 `arg-picker` 不在本次修改中。

## Decisions

| Decision     | Value                                                                                                                                                                  | Why                                                                                                                                       |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 方案         | rola 侧绕过 `arg-picker` 的 `PathBuf` picker，改用 `arg![String]` 加 `PathBuf::from`，不修 `just_fmt` 或 `arg-picker`                                                  | 用户选定；rola 现有的 `whole`、`absolute` 和 `rorolala_utils_location::normalize` 已能正确处理开头的 `..`，本地 workaround 不依赖上游发版 |
| 范围         | issue #23 列出的 8 处 `arg![PathBuf]` 全部修改：`fs-ops mv` 两处、`fs-ops cp` 两处、`fs-ops rm` 一处、`create` 一处、`storage create` 一处、`storage write-file` 一处  | 用户选定；这些位置都受同一个 picker 行为影响                                                                                              |
| 公共入口     | 新增 `app/cli/rola/src/path_arg.rs`，导出 `ARG_PATH: PickerArg<'static, String> = arg![String]` 与 `raw_path(raw: String) -> PathBuf`                                  | 让 8 处共享同一个绕过点和同一条 `// WORKAROUND:` 说明，命令仍各自负责当前目录与规范化                                                     |
| 标记         | `// WORKAROUND:` 写在 `path_arg.rs` 的 `ARG_PATH` 上，说明 `arg-picker` 经 `just_fmt::fmt_path_str` 丢掉开头的 `..`、rola 改为取原始字符串、上游保留开头的 `..` 后删除 | 项目规则要求 workaround 说明为什么成立、绕过什么、何时能去掉                                                                              |
| 用户可见文案 | 不新增或修改任何 i18n 键；错误文案与结果文案保持原样                                                                                                                   | 只改变路径解析结果，不改变命令接口或输出格式                                                                                              |
| 测试         | 在 `tests/cli/src/main.rs` 的 `movement`、`creation`、`foreign_storage` 中加入从子目录使用 `../` 的回归用例                                                            | 覆盖 issue 的复现路径和全部 6 个命令                                                                                                      |
| Changelog    | 按 `changelog-entry` 技能写一条 `bugfix`，scope 为 `["app", "rola"]`，正文列出受影响的命令                                                                             | `0.5.0` 的 Unreleased 段落没有引入这些路径解析行为的条目，且改动跨 `fs-ops`、`create` 和 `storage`                                        |

## Current state

- `arg-picker 0.4.0` 的 `SinglePickable for PathBuf`（`src/builtin/pick_pathbuf.rs:8-13`）调用 `just_fmt::fmt_path_str(str)`。
- `just_fmt 0.2.1` 的 `normalize_path`（`src/path.rs:179-203`）遇到 `Component::ParentDir` 且 `components` 为空时直接丢弃该组件，`PathFormatterConfig::default()` 的 `resolve_parent_dirs` 为 `true`，所以 `../sharp.svg` 变成 `sharp.svg`。
- `rorolala_utils_location::normalize`（`utils/location/src/normalize.rs:17-31`）在 `..` 前面没有可弹出的普通组件时保留 `..`，所以问题发生在命令收到路径之前。
- `fs-ops` 已有自己的整路径处理：`mv.rs:438-445` 的 `whole`、`cp.rs:602-609` 的 `whole`、`rm.rs:145` 的 `normalize`。`cmd_create.rs:156-163` 的 `absolute` 和 `handle_create_storage` 里的 `absolute` 也会规范化。`storage write-file` 直接把路径交给 `is_file` 和 `store.put_file`，相对路径按进程当前目录解析。
- 受影响的 8 处：`app/cli/rola/src/cmd_fs_ops/mv.rs:91,98`、`app/cli/rola/src/cmd_fs_ops/cp.rs:99,106`、`app/cli/rola/src/cmd_fs_ops/rm.rs:86`、`app/cli/rola/src/cmd_create.rs:70`、`app/cli/rola/src/storage/cmd_storage_create.rs:55`、`app/cli/rola/src/storage/cmd_storage_write_file.rs:96`。

## Steps

### S1. 增加共享的原始路径参数模块

- **Files**: `app/cli/rola/src/path_arg.rs`（新文件）、`app/cli/rola/src/main.rs:74`（模块声明）
- **Change**: 新建 `path_arg` 模块，写入下面的内容，并在 `main.rs` 的模块列表中按字母顺序加入 `mod path_arg;`，位置在 `mod pager;` 与 `mod progress;` 之间。`raw_path` 不调用 `just_fmt`，也不做规范化，保留参数里的 `..`、`./` 和分隔符，交给命令自己的 `whole`、`absolute` 或 `normalize`。

```rust
//! A path argument read as the caller wrote it.

use std::path::PathBuf;

use mingling::{macros::arg, picker::PickerArg};

// WORKAROUND: `arg-picker` picks `PathBuf` through `just_fmt::fmt_path_str`, which drops a leading
// `..` when there is nothing before it to pop (rorolala-vcs/rorolala-vcs#23). Picking the raw
// string and converting here lets the command's own `normalize` keep the whole spelling. Remove
// this once `arg-picker` or `just_fmt` preserves a leading `..`.
/// A positional path argument as the caller typed it.
pub const ARG_PATH: PickerArg<'static, String> = arg![String];

/// The path a picked argument names, without normalising it.
///
/// The command adds the run's directory and normalises the path where it reads it.
#[must_use]
pub fn raw_path(raw: String) -> PathBuf {
    PathBuf::from(raw)
}
```

- **Verify**: `cargo check -p rola`
- **Status**: done 2026-12-17

### S2. 让 fs-ops mv、cp、rm 使用原始路径参数

- **Files**: `app/cli/rola/src/cmd_fs_ops/mv.rs`、`app/cli/rola/src/cmd_fs_ops/cp.rs`、`app/cli/rola/src/cmd_fs_ops/rm.rs`
- **Change**:
    - 三个文件从 `mingling::macros` 的导入中移除不再使用的 `arg`，并加入 `use crate::path_arg::{ARG_PATH, raw_path};`。
    - `fs_ops_mv`（`mv.rs:89-120`）的两处 `arg![PathBuf]` 改为 `ARG_PATH`；匹配结果后的 `from` 与 `to` 由 `String` 变为 `raw_path(from)` 与 `raw_path(to)` 再放进 `StateFsOpsMv`。
    - `fs_ops_cp`（`cp.rs:97-128`）同样改两处 `arg![PathBuf]`，`StateFsOpsCp` 的 `from` 与 `to` 使用 `raw_path`。
    - `fs_ops_rm`（`rm.rs:84-105`）改一处 `arg![PathBuf]`，`StateFsOpsRm` 的 `path` 使用 `raw_path(path)`。
    - `StateFsOpsMv`、`StateFsOpsCp`、`StateFsOpsRm` 的字段类型和三处 handler 的 `whole`、`normalize`、`destination`、`against_itself` 逻辑都不改。
- **Verify**: `cargo check -p rola`
- **Status**: done 2026-12-17

### S3. 让 create 与 storage 命令使用原始路径参数

- **Files**: `app/cli/rola/src/cmd_create.rs`、`app/cli/rola/src/storage/cmd_storage_create.rs`、`app/cli/rola/src/storage/cmd_storage_write_file.rs`
- **Change**:
    - `cmd_create.rs` 加入 `use crate::path_arg::{ARG_PATH, raw_path};`，保留 `arg` 导入供 `ARG_STORAGE` 使用；`create`（`cmd_create.rs:67-80`）的 `arg![PathBuf]` 改为 `ARG_PATH`，`StateCreatePath` 的 `path` 使用 `raw_path(path)`。
    - `cmd_storage_create.rs` 移除 `arg` 和 `std::path::PathBuf` 导入，加入 `crate::path_arg::{ARG_PATH, raw_path}`；`storage_create`（`cmd_storage_create.rs:53-58`）改为 `.pick_or_route(ARG_PATH, ...)` 与 `StateCreateStoragePath::from(raw_path(path)).into()`。
    - `cmd_storage_write_file.rs` 移除 `arg` 导入，加入 `crate::path_arg::{ARG_PATH, raw_path}`；`storage_write_file`（`cmd_storage_write_file.rs:94-105`）改为 `.pick_or_route(ARG_PATH, ...)` 与 `StateStorageWriteFile::from(raw_path(file)).into()`。`PathBuf` 导入保留，`StateStorageWriteFile` 仍以它为字段类型。
    - 三个 handler 中现有的 `absolute`、`is_file` 与报错逻辑不改。
- **Verify**: `cargo check -p rola`
- **Status**: done 2026-12-17

### S4. 补 CLI 回归用例

- **Files**: `tests/cli/src/main.rs`
- **Change**:
    - 在 `movement`（`main.rs:1500`）末尾加入从子目录使用 `../` 的纯路径用例：创建 `files/above/inside`，在 `files/above` 放 `source.txt`、`copy.txt`、`same.txt`，在 `inside` 放同名 `same.txt`；以 `inside` 为当前目录运行 `fs-ops mv ../source.txt ./moved.txt`，断言退出 0、`inside/moved.txt` 存在且父目录 `source.txt` 消失；运行 `fs-ops cp ../copy.txt ./copied.txt`，断言退出 0、双方都存在；运行 `fs-ops rm ../same.txt`，断言退出 0、父目录 `same.txt` 消失且 `inside/same.txt` 仍在。
    - 在 `creation`（`main.rs:604`）末尾加入创建用例：创建 `empty/relative-create/inner`，以 `inner` 为当前目录运行 `create ../made`，断言退出 0 且 `empty/relative-create/made/.rola/workspace.toml` 存在。
    - 在 `foreign_storage`（`main.rs:1641`）末尾加入存储用例：创建 `root/child`，以 `child` 为当前目录运行 `storage create ../relative-store`，断言退出 0 且 `root/relative-store/rolast.toml` 存在；创建 `ws/write-child` 和 `ws/nested-write.txt`，以 `write-child` 为当前目录运行 `storage write-file ../nested-write.txt`，断言退出 0 且 stdout 含 `blake3:`。
    - 每个断言沿用现有的 `checked.exits`、`checked.wants`、`checked.stdout_has` 与 `said(&ran)`。
- **Verify**: `cargo ci integration-test`
- **Status**: done 2026-12-17

### S5. 写 changelog

- **Files**: `dev/CHANGELOG-DETAILS.md`、`CHANGELOG.md`
- **Change**: 加载 `changelog-entry` 技能，按它的流程执行 `cargo changelog write-reset`，在 `__CHANGELOG_DRAFT.md` 写一条 `bugfix`：summary 说明路径参数保留开头的 `..`，scope 为 `["app", "rola"]`，正文点名 `fs-ops mv/cp/rm`、`create`、`storage create` 和 `storage write-file`。随后运行 `cargo changelog write` 生成摘要，不手改 `CHANGELOG.md`。
- **Verify**: `cargo changelog get-version` 后检查 `dev/CHANGELOG-DETAILS.md` 的 `# 0.5.0 (Unreleased)` 下新增条目，且 `CHANGELOG.md` 的对应链接指向它
- **Status**: done 2026-12-17

### S6. 导出 CLI

- **Files**: `build/bin`（由 `cargo dev export-cli` 写出）
- **Change**: 重新导出 `rola` 程序，供用户直接验证修复后的行为。只导出 CLI，不运行完整 `cargo dev export`。
- **Verify**: `cargo dev export-cli`
- **Status**: done 2026-12-17

## User-facing text

无新增或修改的用户可见文案。错误文案与结果文案保持原样，只改变路径参数被解析到的位置。

## Verification

实现完成后按顺序跑触及的步骤：

1. `cargo ci fmt`
2. `cargo ci fmt-check`
3. `cargo ci test`
4. `cargo ci clippy`
5. `cargo ci doc`
6. `cargo ci integration-test`
7. `python .agents/skills/write-documents/scripts/check_symbols.py app/cli/rola/src/path_arg.rs app/cli/rola/src/main.rs app/cli/rola/src/cmd_fs_ops/mv.rs app/cli/rola/src/cmd_fs_ops/cp.rs app/cli/rola/src/cmd_fs_ops/rm.rs app/cli/rola/src/cmd_create.rs app/cli/rola/src/storage/cmd_storage_create.rs app/cli/rola/src/storage/cmd_storage_write_file.rs tests/cli/src/main.rs todo/plan-relative-path-arguments/README.md`
8. `cargo dev export-cli`

`cargo ci i18n` 不需要：没有新增或修改 i18n 键。`cargo ci generated` 不需要：没有改生成文件或生成输入。`cargo ci dotnet-lint`、`cargo ci dotnet-check` 与 `cargo ci cpp-header` 不需要：没有改 C# 或 C ABI。最终交付前按项目规则运行 `python dev/clean-up/clean-up-worktree.py`。

## Out of scope

- 修改 `just_fmt` 的 `normalize_path` 或 `arg-picker` 的 `SinglePickable for PathBuf`，以及两者版本升级。
- 改 `arg-picker` 对其他调用方的 `PathBuf` 行为。
- 删除 `path_arg::ARG_PATH` 的 workaround；等上游保留开头的 `..` 后另开改动。
- Desktop 与 C ABI 的路径处理；它们不经过 `arg-picker`。
- 其他非路径参数或已经使用 `arg![String]` 的命令参数。

## Revisions

| Date       | Base    | What changed                                                                                                                  |
| ---------- | ------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-17 | 239b7d9 | First draft from issue #23; scope chosen as all 8 `arg![PathBuf]` sites.                                                      |
| 2026-12-17 | 239b7d9 | 取消归档；`arg-picker` `0.5.0` 与引入它的 mingling 新版本落地后，把 8 处路径参数切回 `arg![PathBuf]` 并删除 `path_arg` 模块。 |

## Open questions

- Q1：目前 mingling 是否已经 re-export 了 `arg-picker` `0.5.0` 的代码？本地 mingling 的 `main` 仍指向 `arg-picker` `0.4.0`，需要确认新版本是否已提升。
