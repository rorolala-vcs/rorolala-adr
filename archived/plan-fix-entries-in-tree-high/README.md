---
base-commit: a56d88c
date: 2026-12-18
work-on: fix/entries-in-tree-high
---

# 修复 entries-in-tree 的高优先问题

## Goal

修复审计 `todo/audit-entries-in-tree/AUDIT-2026-12-18-041635.md` 中的四个 High 问题：树内 entry 写操作缺失 journal 导致 `rola undo` 回退错误操作；`tree refresh-entries` 不递归常见的 tree target；`tree refresh-entries` 不取回 Vault 上的新版本内容；`fs-ops mv/cp` 静默覆盖树内已有目标并丢掉目标 entry 的记录。完成后，`track`、`retrack`、`tweak`、`cut`、`collapse` 和 `fs-ops mv/cp` 对树内 entry 的改动都能被 `undo` 正确还原，刷新能递归更新 tree target 并可取回内容，树内已有目标会被拒绝且工作区与 staging 不变。

## Decisions

| Decision           | Value                                                                                                                                                    | Why                                                                               |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| undo 记录范围      | 现有已开 `Journal` 且会写树 staging 的命令：`track`、`retrack`、`tweak`、`cut`、`collapse`、`fs-ops mv`、`fs-ops cp`；`align` 保持现状并改用共享 helper  | 这些命令已经有 undo 入口；先覆盖审计复现的路径                                    |
| undo 记录方式      | 在 `src/write/journal.rs` 提供 staging 快照 helper，对运行前后每个 Layout 树（含根树 `.`）的 `staging_state` 比较，变化时写 `Effect::tree_staged`        | 复用 `align` 已实现的 `StagingState` 与 `Effect::TreeStaged`，不改变 journal 格式 |
| undo 不做的事      | `tree add`、`tree rm`、`tree reset`、`refresh-entries`、`hold`/`giveup`、`bring` 的非根树落地不新增 journal                                              | 这些命令目前没有完整的 undo 语义，本轮只修审计确认的路径                          |
| 刷新递归           | `record.is_tree()` 先递归进入内部位置，`copy` 里没有外层 head 不再阻止递归；内部没有写入且外层无 head 时才报告 `unknown`                                 | 文档与计划 S11 要求递归刷新 tree target                                           |
| 刷新内容取回       | `ensure` 得到 projection key 后，若本地 store 没有该对象，先用 `Sources::bring` 取回 `[key]`，再写工作区；没有 sources 或取不到时仍报原错误              | 计划 S11 曾承诺失败后走 `sources.bring`，当前代码漏了文件分支                     |
| fs-ops 目标占用    | 目标在 `Position::Entry` 时，先检查 `entry::place_free` 和工作区路径是否存在，任一占用就以 `FsOpsBlock::Taken` 拒绝，复用 `EC_ERR_FS_OPS_BLOCKED` 退出码 | 与 Layout 目标的 `FsOpsBlock::Named` 对齐，避免覆盖未跟踪文件或已有 entry         |
| fs-ops 文案        | 新增 `fs_ops.err_blocked_taken`，原文见下面 User-facing text                                                                                             | 新拒绝需要可读的英文和中文文案                                                    |
| 历史命令与失效类型 | `tweak`、`cut`、`collapse`、`retrack` 的 entry 写入继续写 staging，不提交树版本                                                                          | 沿用计划的 Q1 规则                                                                |

## User-facing text

`app/cli/rola/i18n/cmd_fs_ops.yml` 新增：

| Key                        | en                                                                                        | zh-CN                                                    |
| -------------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `fs_ops.err_blocked_taken` | "`%{path}` already holds a file or an entry here, and a move or copy does not replace it" | "`%{path}` 此处已有一个文件或条目，移动或复制不会覆盖它" |

## Steps

### S1. 让树 staging 写入进入 journal

- **Files**: `src/write/journal.rs`, `app/cli/rola/src/cmd_align.rs:453-471`, `app/cli/rola/src/cmd_track.rs:449-466`, `app/cli/rola/src/cmd_retrack.rs:422-487`, `app/cli/rola/src/cmd_tweak.rs:600-617`, `app/cli/rola/src/cmd_cut.rs:308-353`, `app/cli/rola/src/cmd_collapse.rs:311-345`, `app/cli/rola/src/cmd_fs_ops/mv.rs:300-417`, `app/cli/rola/src/cmd_fs_ops/cp.rs:233-297`
- **Change**: 把 `cmd_align.rs` 私有的 `tree_states` 移到 `src/write/journal.rs`，增加可复用的 staging 快照类型（例如 `StagingSnapshot::capture(root, layout)` 读取 Layout 中每个 kind 为 Tree 的路径的 `staging_state`，并包含根树 `.` 当 `.rola-tree` 存在；`record_changes(before, root, layout_after, journal)` 取前后树路径并集，比较后对变化的树写 `Effect::tree_staged`）。`align` 改为调用该 helper，行为不变。上述每个命令在成功路径上、写入 Layout 和文件 effect 之后、调用 `journal.finish()` 之前，记录 staging 变化；失败或被拒绝的路径不写 journal。`track` 对树根的提交清空 staging 时也要记录，使 `undo` 同时恢复 Layout 树版本和 staging。`fs-ops mv/cp` 在 `write_place` 之后用同样的 helper 记录目标树和源树的 staging 变化。
- **Verify**: `cargo ci test -p librorolala`，`cargo test -p rola`，新增 CLI 用例在 `tests/cli` 的 `tree_history` 或 `tree_moves` 中覆盖：树内 entry `track` 后 `undo` 同时恢复 Layout 树版本与 staging；`tweak`、`retrack`、`cut`、`collapse` 后 `opslog` 出现对应命令且 `undo` 撤回 staging 变化；`fs-ops mv/cp` 后 `undo` 恢复 staging
- **Status**: done 2026-12-18

### S2. 让 refresh-entries 递归进入 tree target

- **Files**: `src/write/refresh.rs:385-520`，`src/write/refresh.rs` 的测试模块
- **Change**: 修改 `refresh_structure`，当 `record.is_tree()` 时先进入 `refresh_target`，不再要求 `copy.entry(record.id())` 先有值。把 `refresh_target` 的 `wanted` 改成 `Option<&MutableData>`：先递归刷新 pinned 结构，内部有写入时按 `entry::write_position` 重建并从内向外重钉父位置，不向 `unknown` 列表写；内部没有写入时，若 `wanted` 存在且版本不同则按原逻辑更新整个子树，若 `wanted` 不存在则把该位置加入 `unknown`。`current` 保持“没有 copy head 或内部不 current 就返回 false”的行为，以便进入完整刷新。新增单测覆盖：外层 tree target 的 UUID 不在 copy 中但内部 entry 版本变化时，内部位置更新并写父 entry 的 V 记录；内部也没有变化时才报告 unknown。
- **Verify**: `cargo ci test -p librorolala`，新增单测名如 `a_tree_target_absent_from_the_copy_still_refreshes_inside`
- **Status**: done 2026-12-18

### S3. 让 refresh-entries 取回不在本地的文件内容

- **Files**: `src/write/refresh.rs:421-438`，`tests/fetch-with/src/main.rs`
- **Change**: 文件分支在 `ensure` 得到 projection key 之后、调用 `extract_file` 之前，如果 `ctx.sources` 存在，先调用 `sources.bring(ctx.scope.store, &[key])` 取回内容对象，再执行 `extract_file`；没有 sources 时保持原行为。这样普通 `rola fetch` 后执行 `tree refresh-entries` 也能取回 Vault 上的新内容，而不是直接报 `no object is stored under ...`。在 `tests/fetch-with/src/main.rs` 增加一个使用真实 Vault 和 daemon 的用例：第二工作区只执行普通 fetch，树上 entry 的版本在 Vault 前进后执行 `RefreshRequest`，检查工作区内容更新、staging V 记录写出、退出成功。
- **Verify**: `cargo ci test -p librorolala`，`cargo ci integration-test` 中 `fetch-with` 套件通过
- **Status**: done 2026-12-18

### S4. 拒绝 fs-ops 覆盖树内已有目标

- **Files**: `app/cli/rola/src/cmd_fs_ops.rs:635-690`，`app/cli/rola/src/cmd_fs_ops/mv.rs:270-350`，`app/cli/rola/src/cmd_fs_ops/cp.rs:200-280`，`app/cli/rola/src/cmd_fs_ops/mv.rs:522-565`，`app/cli/rola/src/cmd_fs_ops/cp.rs:482-520`，`app/cli/rola/i18n/cmd_fs_ops.yml`
- **Change**: 在 `FsOpsBlock` 增加 `Taken` 变体并在 `ErrorFsOpsBlocked::reason` 中渲染 `fs_ops.err_blocked_taken`。在 `mv` 和 `cp` 确定树参与并解析出 `Places` 后、执行任何文件系统移动或复制之前，若 `places.to` 是 `Position::Entry { tree, path }`：用 `entry::place_free(records.scope(), tree, path)` 检查 staging 结构是否占用，并检查目标路径在磁盘上是否已存在（含未跟踪文件、目录和符号链接）；任一被占用就返回 `ErrorFsOpsBlocked { path, kind: FsOpsBlock::Taken }`，不移动或复制任何文件，不写 staging、主布局和 journal。目标为目录容器时，先经 `cmd_fs_ops::destination` 解析出最终路径再检查。`Layout` 对 `Layout` 的 `cp` 覆盖行为保持不变。
- **Verify**: `cargo ci test -p librorolala`，`cargo test -p rola`，`cargo ci i18n`，`tests/cli` 的 `tree_moves` 增加以下拒绝检查：`mv`/`cp` entry 到已有 entry、到树内普通文件、到未跟踪文件、Layout 文件到树内已有 entry、树内 entry 到 Layout 已有文件；每个检查验证退出码 111、源与目标文件存在且内容不变、staging 无新增、Layout 无变化
- **Status**: done 2026-12-18

### S5. 更新文档和 changelog

- **Files**: `book/vcs-knowledge/tree.md`，`dev/CHANGELOG-DETAILS.md`，`CHANGELOG.md`
- **Change**: 在 `book/vcs-knowledge/tree.md` 的 undo 与 refreshing 段落写明：`track`、`retrack`、`tweak`、`cut`、`collapse` 和 `fs-ops mv/cp` 的树 staging 变化可被 `undo` 还原；`refresh-entries` 在本地没有内容时会从已绑定 Vault 取回，且会递归进入不在 Vault Layout 副本中的 tree target；`fs-ops mv/cp` 不覆盖树内已占用目标。按 `changelog-entry` skill 用 `cargo changelog` 添加修复条目并重新生成 `CHANGELOG.md`。
- **Verify**: `cargo ci generated`，`cargo changelog` 检查通过
- **Status**: done 2026-12-18

## Verification

按顺序运行本次改动触及的步骤：

1. `cargo ci fmt-check`
2. `cargo ci i18n`
3. `cargo ci test -p librorolala`
4. `cargo test -p rola`
5. `cargo ci integration-test`
6. `cargo ci clippy`
7. `cargo ci doc`
8. `cargo ci generated`

未触及 C ABI 头文件、C# binding、Desktop 和 `.NET` 项目，因此不跑 `cargo ci dotnet-lint` 和 `cargo ci dotnet-check`。本机已知 `cargo ci test` 全量在 `modules/workspace` 有既有失败，若用户要求全量门禁再单独报告。

## Out of scope

- `tree add`、`tree rm`、`tree reset`、`tree refresh-entries`、`hold`/`giveup` 和 `bring` 的树内落地不新增 journal 支持。
- `fs-ops cp` 在 Layout 到 Layout 之间覆盖已有路径的既有行为。
- `fs-ops rm` 对树内 entry 的语义不变。
- C ABI 与 Desktop 的 undo 展示不改。

## Revisions

| Date       | Base    | What changed |
| ---------- | ------- | ------------ |
| 2026-12-18 | a56d88c | 初始草稿     |

## Open questions
