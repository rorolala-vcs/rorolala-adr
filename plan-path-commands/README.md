---
base-commit: 17d3108
date: 2026-12-07
work-on: wip/path-commands
---

# `rola rm` / `cp` / `mv` 上移与 `--stage-in-tree`

> 状态：草稿。Q1 到 Q18 已确认，Q19 保持开放：tree 形态未定。Q19 解决前不要运行 `work`。
>
> **实现前注意**：即使 `## Open questions` 清空，也不要直接进入 `work`。这个计划同时改 CLI 命令、`fs-ops` 操作体、树暂存、journal/undo、Desktop opslog 和跨形态语义，变更面很大。先做一次整体复核，确认 S1/S1b 的边界、跨形态的纯文件创建边界、S5/S6 的 journal 形状和 Desktop 映射，再开始实现。

## Goal

把 `cp` / `mv` / `rm` 提升为根级路径操作，让单文件工作区和树在同一个意图下保持记录一致。保留 `tree add|rm` 作为树的暂存原语，不提供根级 `rola add`。为三个根命令增加 `--stage-in-tree`，把受影响路径的变化显式暂存进最近的树。跨形态 `cp` 把目标侧按工作树新增处理，跨形态 `mv` 把源侧记作丢失、目标侧按工作树新增处理，并在 `mv` 时向 stderr 输出警告。树→单文件只创建普通文件，之后由 `track` 记录版本。同 Workspace 内一次命令对应一条 journal；跨 Workspace 的 `mv` 在两侧各写一条。`fs-ops` 保持原样，Desktop 现有的调用继续可用。

## Decisions

| Decision     | Value                                                                     | Why                                                  |
| ------------ | ------------------------------------------------------------------------- | ---------------------------------------------------- |
| 根命令       | `rola cp` / `rola mv` / `rola rm`                                         | 路径操作是形态无关的高频意图；`fs-ops` 是实现名      |
| 暂存原语     | 保留 `tree add` / `tree rm`                                               | 暂存只属于树；单文件工作区没有暂存区                 |
| 根级 `add`   | 不提供                                                                    | 单文件工作区对应的动作是 `track`                     |
| 暂存开关     | `--stage-in-tree`                                                         | 显式组合工作树操作与暂存；默认只动工作树             |
| flag 名称    | 只用 `--stage-in-tree`，不加短别名                                        | Q4 已定；语义明确优先于少打字                        |
| 默认暂存     | 只显式 `--stage-in-tree` 才暂存                                           | Q3 已定；避免树内操作悄悄改暂存区                    |
| 兼容         | `fs-ops` 保持原样，不标记 advanced，不打印警告                            | Q6 已定；Desktop preset 仍可继续调用                 |
| 一致性       | 根命令在单文件、树、git-rola 和工作区外都保持现有记录一致                 | 上移不能只照顾一种形态                               |
| 树解析       | 向上取最近的 `.rola-tree` 祖先                                            | 与 `Tree::locate` 的规则一致                         |
| 未跟踪删除   | `--stage-in-tree` 报错                                                    | 没有可暂存的记录，不能静默忽略                       |
| `tree rm`    | 保持默认删除工作树，`--cached` 只暂存                                     | Q2 已定；根命令用 `cached: true` 暂存                |
| undo         | 暂存写进 journal，`undo` 一起回退                                         | Q10 已定；同 Workspace 一次操作一条记录              |
| 跨工作区 mv  | 两侧各自暂存，各写一条 journal                                            | Q9 已定；`undo` 按 Workspace 分别执行                |
| 暂存失败     | 先写文件与 Layout 的 journal，再暂存                                      | Q16 已定；失败仍可 `undo` 已写入的部分               |
| 跨形态 cp/mv | cp 目标侧按工作树新增；mv 源侧丢失、目标侧按工作树新增；mv 需 stderr 警告 | Q1 已定；树→单文件是纯文件创建，Q18 已定             |
| 目录与整棵树 | 支持目录递归和整棵树；树根按 Layout 条目处理                              | Q8 已定；嵌套树是独立条目                            |
| 树根删除     | `--stage-in-tree` 拒绝删除树根或包含树根的目录                            | Q17 已定；`.rola-tree` 和暂存无法完整恢复            |
| 操作日志     | 根命令和 `fs-ops` 都用 `cp` / `mv` / `rm` 作为 journal 名                 | Q11 已定；Desktop 同时识别新旧日志名                 |
| JSON         | 采用 IDEA 的 `command` / `stage_in_tree` / `effects` 形状                 | Q11 已定；effect 用 `path`、`kind`、`tree`、`staged` |
| 单文件 cp    | 保持创建新条目，历史从源版本开始                                          | Q5 已定；不回退已有能力                              |
| 文案         | 采用 Q15 的最终中英文文案                                                 | Q15 已定；成功结果复用现有 `fs_ops.result_*`         |
| rm 危险处理  | 沿用现状，不确认，不加 `--dry-run`                                        | Q7 已定；`opslog` 和 `undo` 是安全网                 |
| 破坏组合     | `--stage-in-tree` 与 `--allow-destroy-workspace` 互斥                     | Q12 已定；暂存需要 Workspace 存在                    |
| 退出码       | 复用 `EC_ERR_FS_OPS_ARGUMENT` 和 `EC_ERR_FS_OPS_FAILED`                   | Q13 已定；不占新的退出码字节                         |
| fs-ops flag  | `fs-ops` 不接受 `--stage-in-tree`，只有根命令有                           | Q14 已定；保持低层原样                               |

官方仓库没有覆盖这次改动的 issue。`#12` 到 `#20` 是刚提交的离线测试问题，与本计划无关。当前工作树有 8 处未提交改动，全部属于 `wip/retrack-result`，本计划不碰它们。

## Current state

### `fs-ops` 已经按形态保持记录

- `fs-ops cp` / `mv` / `rm` 从路径本身找 Workspace，不依赖当前目录（`app/cli/rola/src/cmd_fs_ops.rs:423-430`）。
- 单文件工作区的复制会在目标路径创建新条目并沿用源版本（`app/cli/rola/src/cmd_fs_ops/cp.rs:326-385` 的 `plan_cp`，`cp.rs:388-427` 的 `record`）。
- 单文件工作区的移动会改 Layout 的路径，UUID 不变（`mv.rs:436-454` 的 `plan_mv`）。
- 单文件工作区的删除会删文件并移除 Layout 条目（`rm.rs:265-274` 的 `plan_rm`）。
- 树内文件没有独立 Layout 条目，`cmd_fs_ops::named` 找不到它，所以 `fs-ops` 只动字节（`app/cli/rola/src/cmd_fs_ops.rs:438-481`，`rm.rs:147-151` 的注释）。
- git-rola 项目走 `rola.toml` / `rola.lock`，`fs-ops` 已有单独分支（`cp.rs:180-195`，`mv.rs:173-225`，`rm.rs:147-178`）。

### `tree rm` 默认会删除工作树

`tree rm` 保持默认删除工作树，只有 `--cached` 只暂存。Q2 已按这个形状定下。

- `cmd_tree_rm.rs:70-71` 写明文件默认也从工作树移除，只有 `--cached` 把它留在原处。
- `src/write/tree_remove.rs:211-213` 在 `!options.cached` 时调用 `take_work`。

因此 `rola rm --stage-in-tree` 在删除文件之后调用 `remove_paths_for_workspace` 时必须用 `cached: true`，不能调用默认的 `tree rm`。暂存步骤不需要新的只暂存删除的库函数，Q2 不再阻塞 S4。

### 最近的树和暂存原语

- `Tree::locate(workspace_root, target)` 从目标向上找最近的 `.rola-tree`，目标可以已经不存在（`modules/tree/src/tree.rs:46-91`）。这正好对应 IDEA 的解析规则。
- 添加或更新用 `librorolala::write::tree::stage_paths`（`src/write/tree.rs:132`）。
- 暂存删除用 `librorolala::write::tree_remove::remove_paths_for_workspace`（`src/write/tree_remove.rs:225`），它的 `RemoveOptions` 有 `cached`、`recursive`、`force`。

### 嵌套树是独立条目

- `scan` 把带有 `.rola-tree` 的目录当作独立条目，父树的结构不包含它（`modules/tree/src/scan.rs:30-35`，`:120-125`）。
- 整棵树在 Layout 里是一个独立条目，`fs-ops` 的 `plan_cp` / `plan_mv` / `plan_rm` 已经按 Layout 条目处理它。
- 因此 `--stage-in-tree` 对树根路径不应该调用父树的 `stage_paths`；父树没有这个条目。树根的新增、移动、删除是 Layout 条目的事。
- 删除树根会带走 `.rola-tree` 和它的暂存区；Q17 已定：`--stage-in-tree` 拒绝这类删除，S3 在操作前检查。

### 操作日志和 Desktop

- `fs-ops` 三个命令现在的 journal 名分别是 `"fs-ops cp"`、`"fs-ops mv"`、`"fs-ops rm"`（`cp.rs:203`，`mv.rs:252`，`rm.rs:196`）。Q11 已定：新运行统一写 `cp` / `mv` / `rm`；旧日志里的 `fs-ops` 名字仍要能被 Desktop 识别。
- `opslog` 直接显示 journal 里的 `command`（`app/cli/rola/src/cmd_opslog.rs:100-105`）。
- Desktop 的 `WorkspaceOpsReading.cs:50-73` 只把 `fs-ops cp/mv/rm` 映射到本地化名称和图标。根命令写 `cp/mv/rm` 后，这里会显示未知命令，直到映射补上。
- Desktop 的 preset 仍直接运行 `fs-ops`（`app/desktop/Plugins/FileSystemPlugin/Presets.cs:65-68`），`AlignCommand.cs:159` 和 `OverviewOperations.cs:356` 也调用 `fs-ops rm`。`fs-ops` 不能在本轮移除。

### `tree add/rm` 不写 journal

`tree add` 和 `tree rm` 只改暂存区，不打开 `Journal`。IDEA 要求 `--stage-in-tree` 作为一次操作记录，并让 `undo` 把工作树、Layout 和暂存区一起回退；当前 journal 格式只记录 Layout 和文件效果（`src/write/journal.rs:59-112`），没有暂存效果。Q10 已定：新增 `Effect::TreeStaged`，记录暂存结构的前后状态和冲突列表，由 `undo` 恢复。

## Proposed semantics

### 共同规则

- 根命令默认只做工作树操作，并保持现有 `fs-ops` 的记录行为。
- `--stage-in-tree` 只处理发生变化且位于某棵树内的路径。
- 一个变化路径属于最近的 `.rola-tree` 祖先，不属于更外层的树。
- 如果没有任何变化路径位于树内，报错，不静默成功。
- 同一 Workspace 内，一条带 `--stage-in-tree` 的命令写一条 journal。
- 跨工作区的 `mv` 是例外：源 Workspace 和目标 Workspace 各写一条，`opslog` 和 `undo` 都要分别在两侧执行。

### `rm`

| 场景             | `rola rm`                      | `rola rm --stage-in-tree`    |
| ---------------- | ------------------------------ | ---------------------------- |
| 单文件条目       | 删文件，移除 Layout 路径和条目 | 没有所属树，报错             |
| 树内已跟踪文件   | 删文件，删除保持未暂存         | 删文件，把删除暂存进最近的树 |
| 树内未跟踪文件   | 删文件                         | 报错，没有可暂存的删除       |
| 未跟踪的普通文件 | 删文件                         | 报错，没有所属树             |

### `cp`

| 场景                   | `rola cp`                      | `rola cp --stage-in-tree`      |
| ---------------------- | ------------------------------ | ------------------------------ |
| 单文件工作区，源已跟踪 | 复制文件，创建新条目，沿源版本 | 报错，没有所属树               |
| 树内文件               | 复制文件，新路径未跟踪         | 复制文件，把新路径暂存进目标树 |
| 源在树内，目标在树外   | 复制文件                       | 报错，目标没有可暂存的变化     |
| 源在树外，目标在树内   | 复制文件                       | 复制并暂存目标路径             |
| 目标已存在             | 按现有 `cp` 规则               | 同左                           |

### `mv`

| 场景                   | `rola mv`                                | `rola mv --stage-in-tree`    |
| ---------------------- | ---------------------------------------- | ---------------------------- |
| 单文件工作区，源已跟踪 | 移动文件，更新 Layout 路径，UUID 不变    | 报错，没有所属树             |
| 同一棵树内             | 移动文件，旧路径删除和新路径新增都未暂存 | 暂存删除旧路径和新增新路径   |
| 不同树之间             | 移动文件，两边都未暂存                   | 源树暂存删除，目标树暂存新增 |
| 树内到树外             | 移动文件，源树未暂存删除                 | 源树暂存删除，目标不处理     |
| 树外到树内             | 移动文件，目标树未暂存新增               | 目标树暂存新增，源不处理     |
| 不同 Workspace         | 移动文件，源 Layout 移除条目，目标未跟踪 | 两侧各暂存，各写一条 journal |
| 单文件条目与树之间     | 现有行为                                 | 首版拒绝，见 Q1              |

### 目录和整棵树

- 目录在树内：`rm` 递归删除并暂存删除；`cp` / `mv` 复制或移动目录，暂存父树里受影响的所有文件路径，嵌套树除外。
- 树根本身：`cp` / `mv` / `rm` 由 `fs-ops` 更新 Layout 条目；`--stage-in-tree` 不向父树暂存树根，因为父树结构不包含它。
- 目录里有嵌套树：`fs-ops` 把嵌套树当独立 Layout 条目处理；父树暂存只覆盖非嵌套树文件。
- 删除树根或包含树根的目录会带走 `.rola-tree` 和暂存；Q17 已定：`--stage-in-tree` 拒绝这类删除。

### 失败处理

- 文件与 Layout 改完后，先把这些效果写进 journal，再执行暂存。
- 暂存失败时保留这条 journal，返回部分失败错误；用户可以 `undo` 回退文件与 Layout 部分，也可以先手动修复暂存。
- 暂存成功时，把 `TreeStaged` 效果追加到同一条 journal，再重写这条记录。
- 部分失败的文案要和成功文案一起在中英文里定下来，见 `## User-facing text`。

### 跨形态 cp/mv

Q1 已定：支持跨形态，但语义按“记录变化”处理。

- `cp`：源侧保持不变，目标侧按目标形态记录为新增。
  - 单文件条目 → 树：目标树出现新路径；`--stage-in-tree` 时暂存这个新增。
  - 树 → 单文件：目标只创建普通文件，不创建 Layout 条目或版本；源树不因 `cp` 变化。之后由 `track` 记录。
- `mv`：源侧记录为丢失，目标侧记录为新增。
  - 单文件条目 → 树：源 Layout 条目移除，目标树出现新路径；`--stage-in-tree` 时暂存新增。
  - 树 → 单文件：源树删除；`--stage-in-tree` 时暂存删除；目标只创建普通文件，不创建 Layout 条目或版本。之后由 `track` 记录。
- 跨形态 `mv` 必须在 stderr 输出警告，说明旧条目或旧路径丢失、新条目或新路径新增。`cp` 不输出这个警告。建议文案：

  ```text
  en: Warning: moving across a file entry and a tree changes the record: the old entry is lost, and the new path is an untracked file until `track` records it.
  zh-CN: 警告：在单文件条目与树之间移动会改变记录：旧条目丢失，新路径在 `track` 记录前只是未跟踪文件。
  ```

- 同 Workspace 内跨形态操作写一条 journal；跨 Workspace 按 Q9 在两侧各写一条。
- 现有 `plan_cp` / `plan_mv` 会把 Layout 条目直接创建或移动到树内路径；S1b 必须先让它们识别树内路径，不能继续把树内路径当普通 Layout 路径。

### 解析与错误

1. 在文件操作之前解析源路径的最近树，在操作之后解析目标路径的最近树。删除和移动会让源路径消失，不能等操作后再找。
2. 对每个变化路径保存树根和相对路径。
3. 如果没有任何路径落入树内，返回“没有可暂存的树”错误。
4. 未跟踪路径的删除返回“该路径没有可暂存的删除”错误。
5. 错误文案需要中英文，具体键名见 `## Open questions` 15。

## User-facing text

Q15 已定。成功结果复用现有 `fs_ops.result_two` / `result_one`，再追加暂存句，不新增箭头符号。其余文案如下：

```text
cp.description
en: Copy a path and keep the record in step
zh-CN: 复制一个路径，并保持记录一致

mv.description
en: Move a path and keep the record in step
zh-CN: 移动一个路径，并保持记录一致

rm.description
en: Remove a path and keep the record in step
zh-CN: 删除一个路径，并保持记录一致

path.flag_stage_in_tree
en: Stage the change in the nearest tree instead of leaving it in the worktree
zh-CN: 把变化暂存进最近的树，而不是只留在工作树

path.result_staged_two
en: Reuse `fs_ops.result_two`, then append " Staged in %{trees}."
zh-CN: 复用 `fs_ops.result_two`，再追加“已暂存到 %{trees}。”

path.result_staged_one
en: Reuse `fs_ops.result_one`, then append " Staged in %{trees}."
zh-CN: 复用 `fs_ops.result_one`，再追加“已暂存到 %{trees}。”

path.err_stage_failed
en: "`%{verb}` changed the worktree and the record, but staging in the tree failed: %{reason}. Run `rola undo` to reverse the recorded part, or fix the staging and try again."
zh-CN: "`%{verb}` 已改变工作树和记录，但暂存到树失败：%{reason}。可运行 `rola undo` 回退已记录的部分，或修复暂存后重试。"

path.err_stage_failed_help
en: The worktree and record changes are recorded; `rola undo` reverses them. Fix the tree and run the command again for the staging part.
zh-CN: 工作树和记录的变化已经写入；`rola undo` 可以回退。修复树后重新运行命令来完成暂存。

path.warn_cross_form_mv
en: "Warning: moving between a file entry and a tree changes the record. The old entry is lost; the new path is a worktree change, untracked until `track`."
zh-CN: "警告：在单文件条目与树之间移动会改变记录。旧条目丢失；新路径是工作树变化，在 `track` 记录前保持未跟踪。"

path.err_no_tree
en: "`--stage-in-tree` needs at least one changed path inside a tree, and none is"
zh-CN: "`--stage-in-tree` 需要至少一个变化路径位于树内，而这次没有"

path.err_no_tree_help
en: Name a path inside a `.rola-tree` tree, or drop `--stage-in-tree`
zh-CN: 请指定 `.rola-tree` 树内的路径，或去掉 `--stage-in-tree`

path.err_tree_delete
en: "`--stage-in-tree` cannot remove `%{path}`: it is a tree root or holds a nested tree"
zh-CN: "`--stage-in-tree` 不能删除 `%{path}`：它是树根，或包含嵌套树"

path.err_tree_delete_help
en: Run `rola rm` without `--stage-in-tree`, or remove the tree with `tree rm` first
zh-CN: 请去掉 `--stage-in-tree` 运行 `rola rm`，或先用 `tree rm` 处理这棵树

path.err_destroy_stage
en: "`--stage-in-tree` and `--allow-destroy-workspace` cannot be given together: staging needs the Workspace to remain"
zh-CN: "`--stage-in-tree` 与 `--allow-destroy-workspace` 不能同时给出：暂存需要 Workspace 继续存在"

path.err_destroy_stage_help
en: Give one of the two flags
zh-CN: 请只给出其中一个 flag
```

## Steps

### S1. 抽出 `fs-ops` 三个 handler 的操作体

- **Files**: `app/cli/rola/src/cmd_fs_ops/cp.rs:141`（`handle_fs_ops_cp`）、`mv.rs:134`（`handle_fs_ops_mv`）、`rm.rs:121`（`handle_fs_ops_rm`）、`cmd_fs_ops.rs:99-125`（`ResultFsOps`）
- **Change**: 把三个 handler 解构 state 之后的操作体移到可复用的函数，例如 `run_cp(state, command: &str) -> Result<FsOpsDone, Next>`。`FsOpsDone` 至少带 `from`、`to` 和实际发生变化的工作树路径。现有 `fs-ops` 命令改为调用这个函数，`command` 继续传 `"fs-ops cp"` 等，行为不变。
- **Verify**: `cargo check -p rola`; `cargo ci integration-test`
- **Status**: pending

### S1b. 让 `fs-ops` 的 `plan_*` 识别树内路径和跨形态

- **Files**: `app/cli/rola/src/cmd_fs_ops/cp.rs:326`（`plan_cp`）、`mv.rs:436`（`plan_mv`）、`rm.rs:269`（`plan_rm`）、`cmd_fs_ops.rs:438`（`touched` 和 `named`）
- **Change**:
  - `FsOpsDone` 为每条变化路径带出形态：普通 Layout 条目、树内文件、工作区外路径，以及所属 Workspace 根。
  - `plan_cp` / `plan_mv` 遇到目标在树内时，不在该路径创建或移动 Layout 条目；目标变化交给树暂存。
  - 树内文件复制或移动到单文件工作区时，不创建 Layout 条目或版本；目标只是普通文件，之后由 `track` 记录。
  - 树内文件移动到单文件工作区时，源树的删除作为树变化，目标只是普通文件。
- **Verify**: 跨形态的集成测试，先覆盖单文件到树，再覆盖树到单文件
- **Status**: pending

### S2. 增加根级 `cp` / `mv` / `rm`，暂不接 `--stage-in-tree`

- **Files**: 新文件 `app/cli/rola/src/cmd_cp.rs`、`cmd_mv.rs`、`cmd_rm.rs`；`app/cli/rola/src/main.rs:26-84` 的模块列表；`app/cli/rola/i18n/rola.yml:30-49` 和 `:89-107` 的顶层帮助；新 i18n 文件
- **Change**:
  - 每个根命令声明 `#[command(node = "cp", entry = EntryCp)]`，参数与 `fs-ops` 同名命令一致，调用 S1 的函数并传 `"cp"` / `"mv"` / `"rm"` 作为 journal 名。
  - 顶层帮助把三个命令放进日常使用组，靠近 `track`；`fs-ops` 保持现有位置和描述，不标 advanced，也不打印警告。
  - 新 i18n 写 help、description、参数错误和结果文案，`en` 与 `zh-CN` 都写。
- **Verify**: `cargo check -p rola`; `rola cp --help`; `rola mv --help`; `rola rm --help`; `cargo ci i18n`
- **Status**: pending

### S3. 增加 `--stage-in-tree` 的解析和最近树定位

- **Files**: 新共享模块 `app/cli/rola/src/cmd_path.rs`；`cmd_cp.rs`、`cmd_mv.rs`、`cmd_rm.rs`；`app/cli/rola/src/complete.rs` 的 flag 完成
- **Change**:
  - 定义 `ARG_STAGE_IN_TREE`，三个根命令都解析它。
  - 在操作前用 `Tree::locate` 为源路径保存 `Tree` 和相对路径；对目标路径在操作后定位。`cp` 只定位目标，`mv` 定位源和目标，`rm` 定位删除前的路径。
  - 一个变化路径都不在树内时返回新错误 `ErrorPathNoTree`。git-rola 项目和工作区外路径同样得到这个错误。
  - `rm` 在删除前检查目标：如果目标本身是树根（`Tree::marked`），或目录下任何位置还有 `.rola-tree`，`--stage-in-tree` 返回新错误 `ErrorPathTreeDelete`，不执行删除。
  - `--stage-in-tree` 与 `--allow-destroy-workspace` 同时给出时返回新错误 `ErrorPathDestroyStage`，不执行操作。
  - 新错误都用 `EC_ERR_FS_OPS_ARGUMENT` 或 `EC_ERR_FS_OPS_FAILED` 渲染，不新增退出码。
  - 完成列表提供该 flag 和路径补全。
- **Verify**: `cargo test -p rola` 的新单元测试覆盖嵌套树、树外路径和 git-rola；`cargo ci i18n`
- **Status**: pending

### S4. 在操作成功后暂存变化路径

- **Files**: `src/write/tree.rs:132`（`stage_paths`）、`src/write/tree_remove.rs:225`（`remove_paths_for_workspace`）、`cmd_path.rs`
- **Change**:
  - 新增或更新路径调用 `stage_paths`，按 S3 保存的树根和相对路径一层一层暂存。目录用现有递归能力，嵌套树由 `fs-ops` 当独立条目处理。
  - 删除路径调用 `remove_paths_for_workspace`，用 `cached: true`，因为 `rola rm` 已经删了字节；目录用 `recursive: true`，`force: false`，让未跟踪或未暂存的工作按现有规则报错。
  - 路径是树根时，不调用父树的 `stage_paths`；Layout 条目由 `fs-ops` 的 `plan_cp` / `plan_mv` / `plan_rm` 处理。
  - 树根或包含树根的目录被删除时，S3 已在操作前拒绝，S4 不会遇到。
  - 同一路径跨树移动时分别调用源树和目标树的暂存函数。
  - 跨工作区的 `mv` 在源 Workspace 和目标 Workspace 各写一条 journal：`FsOpsDone` 需要带出两侧的 Workspace 根和各自的变化路径，`cmd_path.rs` 分别暂存并分别 `Journal::finish`。
  - 文件与 Layout 改完后、暂存之前，先把这些效果写进 journal；暂存失败时保留它并返回部分失败错误。
- **Verify**: 单文件、同一树、跨树、树内外、嵌套树、目录递归、跨工作区和未跟踪删除的集成测试；暂存失败的 undo 用例
- **Status**: pending

### S5. 把暂存写进 journal，让 `undo` 一起回退

- **Files**: `src/write/journal.rs:59-112`（`Effect`）、`src/write/undo.rs:363`（effect 分派）、`src/write/undo.rs:479`（是否仍然成立）、`src/write/undo.rs:540`（恢复动作）、`cmd_path.rs`
- **Change**:
  - 给 `Effect` 加一个 `TreeStaged` 变体：
    ```rust
    /// A tree's staging area was changed.
    TreeStaged {
        /// The tree root, relative to the Workspace.
        tree: String,
        /// The staged structure before, as the encoded `staged-tree` bytes.
        before: Option<String>,
        /// The staged structure after.
        after: Option<String>,
        /// The conflicts before.
        before_conflicts: Vec<String>,
        /// The conflicts after.
        after_conflicts: Vec<String>,
    }
    ```
  - `Staging::structure_path` 是 `.rola-tree/staging/staged-tree`，`Staging::conflicts` 和 `Staging::write_conflicts` 分别读写冲突列表（`modules/tree/src/staging.rs:78-97`、`:130-148`、`:287-300`）。
  - `undo` 的 effect 分派加 `TreeStaged`：用 `before` 写回暂存结构，`None` 时删除 `staged-tree`；用 `before_conflicts` 写回冲突。`after` 和 `after_conflicts` 用于判断效果是否仍然成立。
  - 记录效果只在暂存结构或冲突确实变化时写入；一次 `mv` 可能写两条 `TreeStaged`（源树和目标树），顺序与文件操作一致。
  - 给 `Journal` 增加“写入后追加/重写同一条记录”的能力：`finish` 现在消费 `self` 并新建文件，S4 需要先写文件与 Layout 效果，再追加 `TreeStaged` 并重写同一条记录。
  - 失败路径的原子性按 Q16 处理：文件与 Layout 的 journal 先落盘，暂存失败仍可 `undo`。
- **Verify**: `cargo test -p librorolala journal`; `cargo test -p librorolala undo`; `cargo ci integration-test` 的 undo 用例
- **Status**: pending

### S6. 根命令的 `--json` 结果

- **Files**: `cmd_path.rs` 的新 `StructuralData` 结果类型；`cmd_cp.rs`、`cmd_mv.rs`、`cmd_rm.rs`
- **Change**: 按 IDEA 的确定形状输出 `command`、`stage_in_tree` 和 `effects`，每个 effect 至少有 `path`、`kind`、`tree`、`staged`。人类输出继续用现有结果文案，暂存时补一句树名。根命令和 `fs-ops` 都写规范名。
- **Verify**: `rola mv --json` 与 `rola mv --json --stage-in-tree` 的字段测试
- **Status**: pending

### S7. Desktop 识别根命令的 opslog 名称

- **Files**: `app/desktop/Plugins/RorolalaVCSPlugin/WorkspaceOpsReading.cs:50-73`
- **Change**: 把 `cp` / `mv` / `rm` 映射到与 `fs-ops cp/mv/rm` 相同的本地化名称和图标，旧名称继续保留。Desktop 的 preset 保持 `fs-ops`，Q6 已定。
- **Verify**: `cargo ci dotnet-check`; `cargo ci dotnet-lint`
- **Status**: pending

### S8. 测试、changelog、导出

- **Files**: `tests/cli/src/main.rs` 的 CLI 集成套件；`dev/CHANGELOG-DETAILS.md`；`build/bin` 的导出
- **Change**: 按 IDEA 的测试矩阵补用例，先覆盖不依赖开放问题的部分：根命令存在、帮助分组、单文件 Layout 行为、树内默认只动字节、Desktop 的 opslog 映射。暂存用例等 S4 解阻后再补。
- **Verify**: `cargo ci integration-test`; `cargo ci dotnet-check`; `cargo dev export-cli`
- **Status**: pending

## Blocked work

- Q19 是实施前的最终确认：tree 形态是否定型。

## Verification

这次改动会触及 CLI、`librorolala`、i18n、Desktop 的 C# 插件和集成套件。实现完成后按顺序跑：

1. `cargo ci fmt-check`
2. `cargo ci i18n`
3. `cargo ci test`
4. `cargo ci clippy`
5. `cargo ci doc`
6. `cargo ci generated`
7. `cargo ci integration-test`
8. `cargo ci dotnet-lint`
9. `cargo ci dotnet-check`
10. `cargo dev export-cli`

没有 C ABI 变更时不需要 `tests/ffi-c`。如果 S5 改了 journal 的 FFI 形状，再加 `cargo ci integration-test` 的 C 套件。

## Out of scope

- 移除 `fs-ops`。它的普通路径行为保持不变；跨形态行为由 S1b 修改。
- 根级 `rola add`。
- Desktop preset 保持 `fs-ops`，不迁移到根命令。
- C ABI 新增路径操作接口；本轮只改 CLI 和 Desktop 的 opslog 读取。

## Revisions

| Date       | Base    | What changed                                                              |
| ---------- | ------- | ------------------------------------------------------------------------- |
| 2026-12-07 | 17d3108 | First draft from the IDEA, with current-code findings and open questions. |
| 2026-12-07 | 17d3108 | Q1-Q18 confirmed; Q19 left open as the tree-shape gate.                   |

## Resolved questions

- Q1：跨形态 `cp` 的目标侧按工作树新增处理，源侧不变；跨形态 `mv` 的源侧按丢失、目标侧按工作树新增处理，并在 `mv` 时向 stderr 输出警告。树→单文件只创建普通文件，不创建 Layout 条目或版本；Q18 已定。
- Q2：`tree rm` 保持当前行为，默认删除工作树，`--cached` 只暂存。`rola rm --stage-in-tree` 用 `cached: true` 暂存删除。
- Q3：默认只做工作树操作，只有显式 `--stage-in-tree` 才暂存。
- Q4：flag 只用 `--stage-in-tree`，不加 `--stage` 短别名。
- Q5：单文件工作区的 `cp` 保持创建新条目，历史从源版本开始；这条规则只用于单文件到单文件，树到单文件按 Q18 是纯文件创建。
- Q6：`fs-ops` 保持原样，不标 advanced，不打印废弃警告；Desktop preset 不迁移。
- Q7：根级 `rm` 沿用现状，不加 `--dry-run`，不默认确认；`opslog` 和 `undo` 是安全网。
- Q8：支持目录递归和整棵树。树根按 Layout 条目处理，父树不为树根暂存；嵌套树是独立条目。
- Q9：跨工作区 `mv` 的 `--stage-in-tree` 在源 Workspace 和目标 Workspace 各写一条 journal，两侧分别暂存。
- Q10：`--stage-in-tree` 的暂存写进 journal，作为一次操作由 `undo` 一起回退。新增 `Effect::TreeStaged`，记录暂存结构和冲突的前后状态。
- Q11：根命令和 `fs-ops` 都用 `cp` / `mv` / `rm` 作为 journal 名；`--json` 采用 IDEA 的 `command` / `stage_in_tree` / `effects` 形状。Desktop 同时识别新旧日志名。
- Q12：`--stage-in-tree` 与 `--allow-destroy-workspace` 互斥，同时给出时直接拒绝。
- Q13：根命令复用 `EC_ERR_FS_OPS_ARGUMENT` 和 `EC_ERR_FS_OPS_FAILED`，不新增退出码。
- Q14：`fs-ops` 不接受 `--stage-in-tree`，只有根命令有；`fs-ops` 保持低层原样。
- Q15：采用计划里的最终中英文文案。成功结果复用 `fs_ops.result_two` / `result_one` 再追加暂存句；部分失败、跨形态警告和三个新错误使用 `## User-facing text` 的文本。
- Q16：文件与 Layout 改完后先把这些效果写进 journal，再暂存；暂存失败时保留 journal，用户可以 `undo` 已写入的部分。
- Q17：`--stage-in-tree` 拒绝删除树根或包含树根的目录，因为 `.rola-tree` 和暂存区无法完整恢复。整棵树的 `cp` / `mv` 仍然支持。
- Q18：树到单文件的 `cp` / `mv` 是纯文件创建：只生成普通文件，不创建 Layout 条目或版本，之后由 `track` 记录。

## Open questions

- Q19：确认目前的 tree 形态是否定型。本计划会同时改树内路径、嵌套树、暂存和 journal；如果 tree 的目录、条目或暂存模型还会重构，实施后 tree 的重构面会成倍变大。Q19 不解决，不应进入 `work`。
