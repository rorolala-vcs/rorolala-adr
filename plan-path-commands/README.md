---
base-commit: ea95549
date: 2026-12-07
work-on: wip/path-commands
---

# `rola rm` / `cp` / `mv` 上移与 `--stage-in-tree`

> 状态：Q1 到 Q18 和 Q20 已确认，Q19 保持开放。实现依赖 `todo/plan-entries-in-tree` 完成；Q19 解决前不要运行 `work`。
>
> **实现前注意**：即使 `## Open questions` 清空，也不要直接进入 `work`。这个计划同时改 CLI 命令、`fs-ops` 操作体、树暂存、journal/undo、Desktop opslog 和跨形态语义，变更面很大。先做一次整体复核，确认 S1/S1b 的边界、entry 与普通文件的边界、S5/S6 的 journal 形状和 Desktop 映射，再开始实现。

## Goal

把 `cp` / `mv` / `rm` 提升为根级路径操作，让单文件工作区和树在同一个意图下保持记录一致。保留 `tree add|rm` 作为树的暂存原语，不提供根级 `rola add`。为三个根命令增加 `--stage-in-tree`，把树内普通文件的变化显式暂存进最近的树。树内 entry 由 `plan-entries-in-tree` 的 `fs-ops` 行为记录：跨形态的 entry 移动创建或移除记录，普通文件仍按工作树新增或丢失处理，并在普通文件 `mv` 时向 stderr 输出警告。同 Workspace 内一次命令对应一条 journal；跨 Workspace 的 `mv` 在两侧各写一条。`fs-ops` 的普通路径行为保持，entry 行为由 `plan-entries-in-tree` 修改，Desktop 现有的调用继续可用。

## Decisions

| Decision     | Value                                                                                | Why                                                                              |
| ------------ | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| 根命令       | `rola cp` / `rola mv` / `rola rm`                                                    | 路径操作是形态无关的高频意图；`fs-ops` 是实现名                                  |
| 暂存原语     | 保留 `tree add` / `tree rm`                                                          | 暂存只属于树；单文件工作区没有暂存区                                             |
| 根级 `add`   | 不提供                                                                               | 单文件工作区对应的动作是 `track`                                                 |
| 暂存开关     | `--stage-in-tree`                                                                    | 只暂存树内普通文件；entry 变化由 `fs-ops` 记录                                   |
| entry 边界   | entry 变化由 `fs-ops` 记录；`--stage-in-tree` 不暂存 entry                           | entry 有自己的 uuid 和 version，暂存普通文件会脱开它                             |
| flag 名称    | 只用 `--stage-in-tree`，不加短别名                                                   | Q4 已定；语义明确优先于少打字                                                    |
| 默认暂存     | 只显式 `--stage-in-tree` 才暂存                                                      | Q3 已定；避免树内操作悄悄改暂存区                                                |
| 兼容         | `fs-ops` 的普通路径行为保持；entry 行为由 `plan-entries-in-tree` 修改                | Q6；Desktop preset 仍可继续调用                                                  |
| 一致性       | 根命令在单文件、树、git-rola 和工作区外都保持现有记录一致                            | 上移不能只照顾一种形态                                                           |
| 树解析       | 向上取最近的 `.rola-tree` 祖先                                                       | 与 `Tree::locate` 的规则一致                                                     |
| 未跟踪删除   | `--stage-in-tree` 报错                                                               | 没有可暂存的记录，不能静默忽略                                                   |
| `tree rm`    | 保持默认删除工作树，`--cached` 只暂存                                                | Q2 已定；根命令用 `cached: true` 暂存                                            |
| undo         | 暂存写进 journal，`undo` 一起回退                                                    | Q10 已定；同 Workspace 一次操作一条记录                                          |
| 跨工作区 mv  | 两侧各自暂存，各写一条 journal                                                       | Q9 已定；`undo` 按 Workspace 分别执行                                            |
| 暂存失败     | 先写文件与 Layout 的 journal，再暂存；entry 变化由 `fs-ops` 记录并进 `TreeStaged`    | Q16 已定；失败仍可 `undo` 已写入的部分                                           |
| 跨形态 cp/mv | entry 互转创建或移除记录；普通文件按工作树新增或丢失；移动普通文件时警告             | Q1 和 Q18；entry 已有记录，不再说“未跟踪”                                        |
| 目录与整棵树 | 支持目录递归和整棵树；`.rola-tree` 目录是独立树，tree target entry 是父树的 entry    | Q8；两种树不能混为一谈                                                           |
| 树根删除     | `--stage-in-tree` 拒绝删除树根或包含树根的目录                                       | Q17 已定；`.rola-tree` 和暂存无法完整恢复                                        |
| 操作日志     | 根命令和 `fs-ops` 都用 `cp` / `mv` / `rm` 作为 journal 名                            | Q11 已定；Desktop 同时识别新旧日志名                                             |
| JSON         | 采用 IDEA 的 `command` / `stage_in_tree` / `effects` 形状                            | Q11 已定；effect 用 `path`、`kind`、`tree`、`staged`，entry 加 `uuid`、`version` |
| 暂存日志     | `Effect::TreeStaged` 同时记录 U/V 记录的前后状态                                     | `plan-entries-in-tree` 的 staging 多了 entries 日志                              |
| 单文件 cp    | 单文件到单文件保持新 uuid；tree entry 到单文件默认新 uuid，`--keep-uuid` 保持源 uuid | Q5 和 Q11；普通文件到单文件仍是纯文件创建                                        |
| keep-uuid    | 根 `cp` 提供 `--keep-uuid`，语义同 `fs-ops cp`；树外到树外报错                       | Q7 和 Q11；根命令复用同一操作体                                                  |
| 文案         | 采用 Q15 的最终中英文文案                                                            | Q15 已定；成功结果复用现有 `fs_ops.result_*`                                     |
| rm 危险处理  | 沿用现状，不确认，不加 `--dry-run`                                                   | Q7 已定；`opslog` 和 `undo` 是安全网                                             |
| 破坏组合     | `--stage-in-tree` 与 `--allow-destroy-workspace` 互斥                                | Q12 已定；暂存需要 Workspace 存在                                                |
| 退出码       | 复用 `EC_ERR_FS_OPS_ARGUMENT` 和 `EC_ERR_FS_OPS_FAILED`                              | Q13 已定；不占新的退出码字节                                                     |
| fs-ops flag  | `fs-ops` 不接受 `--stage-in-tree`，只有根命令有                                      | Q14 已定；普通路径保持低层                                                       |

官方仓库没有覆盖这次改动的 issue。`#12` 到 `#20` 是刚提交的离线测试问题，与本计划无关。当前工作树干净。

## Current state

### `fs-ops` 已经按形态保持记录

- `fs-ops cp` / `mv` / `rm` 从路径本身找 Workspace，不依赖当前目录（`app/cli/rola/src/cmd_fs_ops.rs:423-430`）。
- 单文件工作区的复制会在目标路径创建新条目并沿用源版本（`app/cli/rola/src/cmd_fs_ops/cp.rs:326-385` 的 `plan_cp`，`cp.rs:388-427` 的 `record`）。
- 单文件工作区的移动会改 Layout 的路径，UUID 不变（`mv.rs:436-454` 的 `plan_mv`）。
- 单文件工作区的删除会删文件并移除 Layout 条目（`rm.rs:265-274` 的 `plan_rm`）。
- 树内 entry 有独立 `Uuid`，由 `plan-entries-in-tree` 的解析层找到；树内普通文件仍没有 Layout 条目。`fs-ops` 要区分两者：entry 变化写树的 staging 和 U/V，普通文件只动字节（`app/cli/rola/src/cmd_fs_ops.rs:438-481`，`rm.rs:147-151` 的注释）。
- `plan-entries-in-tree` 会给 `fs-ops cp` 增加 `--keep-uuid`，并让 `fs-ops cp/mv` 在 entry 跨形态时写 staging。本计划复用这些行为，不重复实现。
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

### 嵌套树和 tree target entry

- `scan` 把带有 `.rola-tree` 的目录当作独立条目，父树的结构不包含它（`modules/tree/src/scan.rs:30-35`，`:120-125`）。
- `plan-entries-in-tree` 的 tree target entry 不是 `.rola-tree` 目录。它是父树结构里的 entry，带 `Uuid` 和 version，投影成一个普通目录。两者要分开：`.rola-tree` 目录是独立 Layout 树，tree target entry 是父树的条目。
- 整棵 `.rola-tree` 树在 Layout 里是一个独立条目，`fs-ops` 的 `plan_cp` / `plan_mv` / `plan_rm` 已经按 Layout 条目处理它。
- 因此 `--stage-in-tree` 对树根路径不应该调用父树的 `stage_paths`；父树没有这个条目。树根的新增、移动、删除是 Layout 条目的事。
- 删除树根会带走 `.rola-tree` 和它的暂存区；Q17 已定：`--stage-in-tree` 拒绝这类删除，S3 在操作前检查。删除 tree target entry 是 entry 删除，不是树根删除。

### 操作日志和 Desktop

- `fs-ops` 三个命令现在的 journal 名分别是 `"fs-ops cp"`、`"fs-ops mv"`、`"fs-ops rm"`（`cp.rs:203`，`mv.rs:252`，`rm.rs:196`）。Q11 已定：新运行统一写 `cp` / `mv` / `rm`；旧日志里的 `fs-ops` 名字仍要能被 Desktop 识别。
- `opslog` 直接显示 journal 里的 `command`（`app/cli/rola/src/cmd_opslog.rs:100-105`）。
- Desktop 的 `WorkspaceOpsReading.cs:50-73` 只把 `fs-ops cp/mv/rm` 映射到本地化名称和图标。根命令写 `cp/mv/rm` 后，这里会显示未知命令，直到映射补上。
- Desktop 的 preset 仍直接运行 `fs-ops`（`app/desktop/Plugins/FileSystemPlugin/Presets.cs:65-68`），`AlignCommand.cs:159` 和 `OverviewOperations.cs:356` 也调用 `fs-ops rm`。`fs-ops` 不能在本轮移除。

### `tree add/rm` 不写 journal

`tree add` 和 `tree rm` 只改暂存区，不打开 `Journal`。IDEA 要求 `--stage-in-tree` 作为一次操作记录，并让 `undo` 把工作树、Layout 和暂存区一起回退；当前 journal 格式只记录 Layout 和文件效果（`src/write/journal.rs:59-112`），没有暂存效果。Q10 已定：新增 `Effect::TreeStaged`，记录暂存结构、冲突列表和 `plan-entries-in-tree` 的 U/V 记录的前后状态，由 `undo` 恢复。

## Proposed semantics

### 共同规则

- 根命令默认只做工作树操作，并保持现有 `fs-ops` 的记录行为。entry 的跨形态变化由 `fs-ops` 记录，不受这个默认影响。
- `--stage-in-tree` 只处理发生变化且位于某棵树内的普通文件。
- 一个普通文件变化路径属于最近的 `.rola-tree` 祖先，不属于更外层的树。如果它落在一个 tree target entry 内部，属于该 entry，`--stage-in-tree` 拒绝。
- 如果没有任何普通文件变化位于树内，报错，不静默成功。
- 同一 Workspace 内，一条带 `--stage-in-tree` 的命令写一条 journal。
- 跨工作区的 `mv` 是例外：源 Workspace 和目标 Workspace 各写一条，`opslog` 和 `undo` 都要分别在两侧执行。

### `rm`

| 场景               | `rola rm`                          | `rola rm --stage-in-tree`           |
| ------------------ | ---------------------------------- | ----------------------------------- |
| 单文件 Layout 条目 | 删文件，移除 Layout 路径和条目     | 没有所属树，报错                    |
| 树内 entry         | 删工作区内容，entry 记录保持未暂存 | 删内容，把 entry 删除暂存进最近的树 |
| 树内普通文件       | 删文件，删除保持未暂存             | 删文件，把删除暂存进最近的树        |
| 树内未跟踪文件     | 删文件                             | 报错，没有可暂存的删除              |
| 未跟踪的普通文件   | 删文件                             | 报错，没有所属树                    |
| `.rola-tree` 树根  | 删文件，移除 Layout 条目           | 拒绝，Q17                           |

### `cp`

| 场景                          | `rola cp`                                                                                                  | `rola cp --stage-in-tree`                |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| 单文件 Layout 到单文件 Layout | 复制文件，创建新条目，沿源版本                                                                             | 报错，没有所属树                         |
| Layout 条目到树内             | `fs-ops` 创建树内 entry，默认新 uuid；`--keep-uuid` 保持源 uuid；写 staging                                | entry 已记录；只有目标普通文件才需要暂存 |
| 树内 entry 到 Layout          | `fs-ops` 创建 Layout 条目，默认新 uuid；`--keep-uuid` 保持源 uuid；tree target 写 `.rola-tree` 和 baseline | 目标在树外，flag 只影响树内普通文件变化  |
| 树内 entry 到树内 entry       | `fs-ops` 创建目标树 entry，默认新 uuid；`--keep-uuid` 保持源 uuid；源 entry 不变                           | 同左                                     |
| 树内普通文件到树内            | 复制文件，目标未跟踪                                                                                       | 复制并暂存目标普通文件                   |
| 树内普通文件到树外            | 复制文件，目标未跟踪                                                                                       | 报错，目标没有可暂存的变化               |
| 树外普通文件到树内            | 复制文件                                                                                                   | 复制并暂存目标路径                       |
| 目标已存在                    | 按现有 `cp` 规则                                                                                           | 同左                                     |
| `cp --keep-uuid` 树外到树外   | 报错                                                                                                       | 报错                                     |

### `mv`

| 场景                          | `rola mv`                                                                                     | `rola mv --stage-in-tree`                |
| ----------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------- |
| 单文件 Layout 到单文件 Layout | 移动文件，更新 Layout 路径，uuid 不变                                                         | 报错，没有所属树                         |
| Layout 条目到树内             | `fs-ops` 移除 Layout 条目，新增树内 entry，uuid 不变，写 staging                              | entry 已记录；只有目标普通文件才需要暂存 |
| 树内 entry 到 Layout          | `fs-ops` 移除树内 entry，新增 Layout 条目，uuid 不变；tree target 写 `.rola-tree` 和 baseline | 目标在树外，flag 只影响树内普通文件变化  |
| 树内 entry 到另一棵树         | `fs-ops` 移除源 entry，新增目标 entry，uuid 不变，两边写 staging                              | 同左                                     |
| 同一棵树内普通文件            | 移动文件，旧路径删除和新路径新增都未暂存                                                      | 暂存删除旧路径和新增新路径               |
| 树内普通文件到树外            | 移动文件，源树未暂存删除，目标未跟踪                                                          | 源树暂存删除，目标不处理                 |
| 树外普通文件到树内            | 移动文件，目标树未暂存新增                                                                    | 目标树暂存新增，源不处理                 |
| 不同 Workspace                | 移动文件，源 Layout 移除条目，目标未跟踪                                                      | 两侧各暂存，各写一条 journal             |
| `.rola-tree` 树根             | 现有 Layout 条目行为                                                                          | 树根不作为父树的 entry 暂存，Q17         |

entry 到 Layout 的 `cp` 或 `mv` 在目标 Layout 已经命名同一 uuid 时拒绝，因为一个 Layout 只能有一个路径命名一个 uuid。tree target 到 Layout 时还要写 `.rola-tree`、baseline 和 local id。

### 目录和整棵树

- `.rola-tree` 目录是独立的 Layout 树。`cp` / `mv` / `rm` 由 `fs-ops` 更新 Layout 条目；`--stage-in-tree` 不向父树暂存树根，因为父树结构不包含它。
- tree target entry 是父树结构里的 entry，不是独立树。对它的 `cp` / `mv` / `rm` 是 entry 操作，不按普通文件递归暂存。
- 普通文件或普通目录在 tree target entry 内部时，属于该 entry 的子结构，不属于外层树的普通文件。`--stage-in-tree` 拒绝这类路径，提示用 `track` 更新子 entry。
- 普通目录在树内：`rm` 递归删除并暂存删除；`cp` / `mv` 复制或移动目录，暂存父树里受影响的普通文件路径。
- 目录里有 `.rola-tree` 嵌套树：`fs-ops` 把嵌套树当独立 Layout 条目处理；父树暂存只覆盖非嵌套树的普通文件。
- 删除 `.rola-tree` 树根或包含树根的目录会带走 `.rola-tree` 和暂存；Q17 已定：`--stage-in-tree` 拒绝这类删除。删除 tree target entry 是 entry 删除，不是树根删除。

### 失败处理

- `fs-ops` 在操作中记录 entry 变化并写 staging；文件与 Layout 效果先写进 journal，再执行普通文件的暂存。
- 操作结束后，无论普通文件暂存是否成功，都捕获受影响树的 staging 前后状态，追加 `TreeStaged` 并重写同一条 journal。`TreeStaged` 要带 structure、conflicts 和 U/V 记录的前后状态。
- 普通文件暂存失败时保留这条 journal，返回部分失败错误；用户可以 `undo` 回退 entry、文件和 Layout 部分，也可以先手动修复暂存。
- 普通文件暂存成功时，同一条 journal 已经带有 `TreeStaged`。
- 部分失败的文案要和成功文案一起在中英文里定下来，见 `## User-facing text`。

### 跨形态 cp/mv

Q1 和 Q18 已定：跨形态分 entry 和普通文件两条路。

- entry：记录随操作走，不产生未跟踪文件。
    - `cp`：源 entry 保持；目标是 Layout 条目或树内 entry，默认新 uuid，`--keep-uuid` 保持源 uuid。tree target 到 Layout 时写 `.rola-tree` 和 baseline。
    - `mv`：源 entry 移除；目标是 Layout 条目或树内 entry，uuid 不变。tree target 到 Layout 时写 `.rola-tree` 和 baseline。
    - entry 变化由 `fs-ops` 写树 staging 和 U/V；`--stage-in-tree` 不参与 entry 记录。
- 普通文件：仍按工作树新增或丢失处理。
    - `cp`：源树不变；目标是未跟踪的普通文件。
    - `mv`：源树删除保持未暂存；目标是未跟踪的普通文件；`--stage-in-tree` 只暂存源树的普通文件删除。
- entry 跨形态不打印警告，因为记录被保留。普通文件跨形态 `mv` 必须在 stderr 输出警告：

    ```text
    en: Warning: moving a plain file between a tree and the worktree changes the record: the old path is lost, and the new path is untracked until `track` records it.
    zh-CN: 警告：在树与工作树之间移动普通文件会改变记录：旧路径丢失，新路径在 `track` 记录前保持未跟踪。
    ```

- 同 Workspace 内跨形态操作写一条 journal；跨 Workspace 按 Q9 在两侧各写一条。
- 现有 `plan_cp` / `plan_mv` 会用 Layout 路径处理树内路径；S1b 必须改用 `plan-entries-in-tree` 的解析层，区分 entry 和普通文件。

### 解析与错误

1. 在文件操作之前解析源路径的最近树，在操作之后解析目标路径的最近树。删除和移动会让源路径消失，不能等操作后再找。
2. 用 `plan-entries-in-tree` 的 `locate` 区分 Layout 条目、树内 entry、树内普通文件和工作区外路径。
3. 对每个变化路径保存树根、相对路径和它是 entry 还是普通文件。
4. 如果没有任何普通文件变化落入树内，返回“没有可暂存的树”错误。`--stage-in-tree` 遇到 entry 路径或 tree target entry 内部的路径时返回“entry 不支持暂存，请用 `track` 或 `retrack`”错误，不把它当普通文件暂存。
5. 未跟踪路径的删除返回“该路径没有可暂存的删除”错误。
6. 错误文案需要中英文，见 `## User-facing text`。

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
en: Stage plain file changes in the nearest tree instead of leaving them in the worktree
zh-CN: 把树内普通文件的变化暂存进最近的树，而不是只留在工作树

path.flag_keep_uuid
en: Keep the entry UUID when the copy crosses a tree
zh-CN: 复制跨树时保留条目的 UUID

path.err_keep_uuid_outside
en: Reuse `fs_ops.err_keep_uuid_outside`: `--keep-uuid` needs a tree on one side
zh-CN: 复用 `fs_ops.err_keep_uuid_outside`：`--keep-uuid` 需要有一侧在树内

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
en: "Warning: moving a plain file between a tree and the worktree changes the record. The old path is lost; the new path is a worktree change, untracked until `track`."
zh-CN: "警告：在树与工作树之间移动普通文件会改变记录。旧路径丢失；新路径是工作树变化，在 `track` 记录前保持未跟踪。"

path.err_stage_entry
en: "`--stage-in-tree` does not stage a tree entry or a path inside one: use `track` or `retrack`"
zh-CN: "`--stage-in-tree` 不暂存树内 entry 或它内部的路径：请使用 `track` 或 `retrack`"

path.err_stage_entry_help
en: A tree entry carries its own version; `track` records it and `retrack` moves it
zh-CN: 树内 entry 有自己的 version；`track` 记录它，`retrack` 移动它

path.err_no_tree
en: "`--stage-in-tree` needs at least one changed plain file inside a tree, and none is"
zh-CN: "`--stage-in-tree` 需要至少一个树内普通文件发生变化，而这次没有"

path.err_no_tree_help
en: Name a plain file inside a `.rola-tree` tree, or drop `--stage-in-tree`
zh-CN: 请指定 `.rola-tree` 树内的普通文件，或去掉 `--stage-in-tree`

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
- **Change**: 在 `plan-entries-in-tree` 的 S9 之后，把三个 handler 解构 state 之后的操作体移到可复用的函数，例如 `run_cp(state, command: &str) -> Result<FsOpsDone, Next>`。`FsOpsDone` 至少带 `from`、`to`、实际发生变化的工作树路径、entry/普通文件的形态、树根和 U/V 记录。现有 `fs-ops` 命令改为调用这个函数，`command` 继续传 `"fs-ops cp"` 等，行为保持 entry 感知的版本。
- **Verify**: `cargo check -p rola`; `cargo ci integration-test`
- **Status**: pending

### S1b. 让 `fs-ops` 的 `plan_*` 识别树内路径和跨形态

- **Files**: `app/cli/rola/src/cmd_fs_ops/cp.rs:326`（`plan_cp`）、`mv.rs:436`（`plan_mv`）、`rm.rs:269`（`plan_rm`）、`cmd_fs_ops.rs:438`（`touched` 和 `named`）
- **Change**:
    - `FsOpsDone` 为每条变化路径带出形态：Layout 条目、树内 entry、树内普通文件、工作区外路径，以及所属 Workspace 根和树。
    - `plan_cp` / `plan_mv` 改用 `plan-entries-in-tree` 的 `locate`。树内 entry 的变化由 `fs-ops` 的 entry 行为写 staging 和 U/V；树内普通文件仍只动字节。
    - 树内 entry 复制或移动到单文件工作区时，创建 Layout 条目：默认新 uuid，`--keep-uuid` 保持源 uuid；tree target 写 `.rola-tree`、baseline 和 local id。树内普通文件移动到单文件工作区仍是纯文件创建，不创建条目。
    - 树内 entry 移动到单文件工作区时，源 entry 移除并写 staging；目标成为 Layout 条目。树内普通文件移动时，源树删除作为普通文件变化，目标只是普通文件。
    - entry 跨形态不打印警告；普通文件跨形态 `mv` 打印警告。
- **Verify**: 跨形态的集成测试，覆盖 entry 和普通文件两条路，以及 `--keep-uuid`
- **Status**: pending

### S2. 增加根级 `cp` / `mv` / `rm`，暂不接 `--stage-in-tree`

- **Files**: 新文件 `app/cli/rola/src/cmd_cp.rs`、`cmd_mv.rs`、`cmd_rm.rs`；`app/cli/rola/src/main.rs:26-84` 的模块列表；`app/cli/rola/i18n/rola.yml:30-49` 和 `:89-107` 的顶层帮助；新 i18n 文件
- **Change**:
    - 每个根命令声明 `#[command(node = "cp", entry = EntryCp)]`，参数与 `fs-ops` 同名命令一致，调用 S1 的函数并传 `"cp"` / `"mv"` / `"rm"` 作为 journal 名。
    - 根 `cp` 增加 `--keep-uuid`，语义和 `plan-entries-in-tree` 的 `fs-ops cp --keep-uuid` 一致；`mv` 不提供这个 flag。
    - 顶层帮助把三个命令放进日常使用组，靠近 `track`；`fs-ops` 保持现有位置和描述，不标 advanced，也不打印警告。
    - 新 i18n 写 help、description、参数错误和结果文案，`en` 与 `zh-CN` 都写。
- **Verify**: `cargo check -p rola`; `rola cp --help`; `rola mv --help`; `rola rm --help`; `cargo ci i18n`
- **Status**: pending

### S3. 增加 `--stage-in-tree` 的解析和最近树定位

- **Files**: 新共享模块 `app/cli/rola/src/cmd_path.rs`；`cmd_cp.rs`、`cmd_mv.rs`、`cmd_rm.rs`；`app/cli/rola/src/complete.rs` 的 flag 完成
- **Change**:
    - 定义 `ARG_STAGE_IN_TREE`，三个根命令都解析它。
    - 在操作前用 `plan-entries-in-tree` 的 `locate` 和 `Tree::locate` 为源路径保存形态、树根和相对路径；对目标路径在操作后定位。`cp` 只定位目标，`mv` 定位源和目标，`rm` 定位删除前的路径。
    - 一个普通文件变化路径都不在树内时返回新错误 `ErrorPathNoTree`。git-rola 项目和工作区外路径同样得到这个错误。
    - 路径是树内 entry 或 tree target entry 内部的路径时返回新错误 `ErrorPathStageEntry`，提示用 `track` 或 `retrack`，不把 entry 当普通文件暂存。
    - `rm` 在删除前检查目标：如果目标本身是 `.rola-tree` 树根（`Tree::marked`），或目录下任何位置还有 `.rola-tree`，`--stage-in-tree` 返回新错误 `ErrorPathTreeDelete`，不执行删除。tree target entry 不是 `.rola-tree` 树根，按 entry 删除处理。
    - `--stage-in-tree` 与 `--allow-destroy-workspace` 同时给出时返回新错误 `ErrorPathDestroyStage`，不执行操作。
    - 新错误都用 `EC_ERR_FS_OPS_ARGUMENT` 或 `EC_ERR_FS_OPS_FAILED` 渲染，不新增退出码。
    - 完成列表提供该 flag、`--keep-uuid` 和路径补全。
- **Verify**: `cargo test -p rola` 的新单元测试覆盖嵌套树、树外路径和 git-rola；`cargo ci i18n`
- **Status**: pending

### S4. 在操作成功后暂存变化路径

- **Files**: `src/write/tree.rs:132`（`stage_paths`）、`src/write/tree_remove.rs:225`（`remove_paths_for_workspace`）、`cmd_path.rs`
- **Change**:
    - 普通文件的新增或更新调用 `stage_paths`，按 S3 保存的树根和相对路径一层一层暂存。目录用现有递归能力，`.rola-tree` 嵌套树由 `fs-ops` 当独立条目处理。
    - 树内 entry 不调用 `stage_paths`。entry 的版本更新走 `track` / `retrack` / `tweak` / `cut` / `collapse`，路径级暂存返回 `ErrorPathStageEntry`。tree target entry 内部的普通文件同样不调用外层树的 `stage_paths`，返回同一个错误，让用户用 `track` 更新子 entry。
    - 普通文件的删除调用 `remove_paths_for_workspace`，用 `cached: true`，因为 `rola rm` 已经删了字节；目录用 `recursive: true`，`force: false`，让未跟踪或未暂存的工作按现有规则报错。树内 entry 的删除也走这个函数，删除的是 staged structure 里的 entry 记录，U/V 记录随之重算。
    - 路径是 `.rola-tree` 树根时，不调用父树的 `stage_paths`；Layout 条目由 `fs-ops` 的 `plan_cp` / `plan_mv` / `plan_rm` 处理。
    - 树根或包含树根的目录被删除时，S3 已在操作前拒绝，S4 不会遇到。
    - 同一路径跨树移动时分别调用源树和目标树的暂存函数。
    - 跨工作区的 `mv` 在源 Workspace 和目标 Workspace 各写一条 journal：`FsOpsDone` 需要带出两侧的 Workspace 根和各自的变化路径，`cmd_path.rs` 分别暂存并分别 `Journal::finish`。
    - 文件与 Layout 效果先写进 journal，再执行普通文件的暂存；entry 变化已由 `fs-ops` 写进 staging。操作结束后无论普通文件暂存是否成功，都把 `TreeStaged` 的前后状态写进同一条 journal；失败时保留它并返回部分失败错误。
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
            /// The staged structure before, as the encoded staging bytes.
            before: Option<String>,
            /// The staged structure after.
            after: Option<String>,
            /// The conflicts before.
            before_conflicts: Vec<String>,
            /// The conflicts after.
            after_conflicts: Vec<String>,
            /// The entry U/V log before, as the bytes of `.rola-tree/staging/entries`.
            before_entries: Option<String>,
            /// The entry U/V log after.
            after_entries: Option<String>,
        }
        ```
    - `Staging::structure_path` 是 `.rola-tree/staging/tree`，`Staging::conflicts` 和 `Staging::write_conflicts` 分别读写冲突列表（`modules/tree/src/staging.rs:78-97`、`:130-148`、`:287-300`）。`plan-entries-in-tree` 增加 `.rola-tree/staging/entries`，`Staging::entry_updates` 和 `Staging::write_entry_updates` 读写它。
    - `undo` 的 effect 分派加 `TreeStaged`：用 `before` 写回暂存结构，`None` 时删除 `.rola-tree/staging/tree`；用 `before_conflicts` 写回冲突；用 `before_entries` 写回 U/V 记录，`None` 时删除它。`after`、`after_conflicts` 和 `after_entries` 用于判断效果是否仍然成立。
    - 记录效果在暂存结构、冲突或 U/V 记录确实变化时写入；一次 `mv` 可能写两条 `TreeStaged`（源树和目标树），顺序与文件操作一致。
    - 给 `Journal` 增加“写入后追加/重写同一条记录”的能力：`finish` 现在消费 `self` 并新建文件，S4 需要先写文件与 Layout 效果，再追加 `TreeStaged` 并重写同一条记录。
    - 失败路径的原子性按 Q16 处理：文件与 Layout 的 journal 先落盘，暂存失败仍可 `undo`。
- **Verify**: `cargo test -p librorolala journal`; `cargo test -p librorolala undo`; `cargo ci integration-test` 的 undo 用例
- **Status**: pending

### S6. 根命令的 `--json` 结果

- **Files**: `cmd_path.rs` 的新 `StructuralData` 结果类型；`cmd_cp.rs`、`cmd_mv.rs`、`cmd_rm.rs`
- **Change**: 按 IDEA 的确定形状输出 `command`、`stage_in_tree` 和 `effects`，每个 effect 至少有 `path`、`kind`、`tree`、`staged`。entry 的 effect 加 `uuid`、`version`、`target_kind`，并带 U/V 的 `update`。人类输出继续用现有结果文案，暂存时补一句树名。根命令和 `fs-ops` 都写规范名。
- **Verify**: `rola mv --json` 与 `rola mv --json --stage-in-tree` 的字段测试
- **Status**: pending

### S7. Desktop 识别根命令的 opslog 名称

- **Files**: `app/desktop/Plugins/RorolalaVCSPlugin/WorkspaceOpsReading.cs:50-73`
- **Change**: 把 `cp` / `mv` / `rm` 映射到与 `fs-ops cp/mv/rm` 相同的本地化名称和图标，旧名称继续保留。Desktop 的 preset 保持 `fs-ops`，Q6 已定。
- **Verify**: `cargo ci dotnet-check`; `cargo ci dotnet-lint`
- **Status**: pending

### S8. 测试、changelog、导出

- **Files**: `tests/cli/src/main.rs` 的 CLI 集成套件；`dev/CHANGELOG-DETAILS.md`；`build/bin` 的导出
- **Change**: 按 IDEA 的测试矩阵补用例：根命令存在、帮助分组、单文件 Layout 行为、树内普通文件默认只动字节、entry 默认被 `fs-ops` 记录、`--keep-uuid`、tree target 到 Layout 的 `.rola-tree` 和 baseline、U/V 记录、`--stage-in-tree` 对 entry 拒绝、Desktop 的 opslog 映射。依赖 `plan-entries-in-tree` 完成后才能跑 entry 用例。
- **Verify**: `cargo ci integration-test`; `cargo ci dotnet-check`; `cargo dev export-cli`
- **Status**: pending

## Blocked work

- Q19 保持开放：等 `todo/plan-entries-in-tree` 落地后再确认 tree 形态是否定型。
- 实现依赖 `todo/plan-entries-in-tree` 完成：entry 数据模型、`fs-ops cp/mv` 的 entry 行为、U/V staging 和 C ABI。
- S1b 和 S4 的 entry 与普通文件边界要在实现前复核。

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

本计划不改 C ABI；tree entry 的 C ABI 由 `plan-entries-in-tree` 的 `cargo dev export-lib` 覆盖。如果 S5 改了 journal 的 FFI 形状，再加 `cargo ci integration-test` 的 C 套件。

## Out of scope

- entry 数据模型、`fs-ops cp/mv` 的 entry 行为、U/V staging 和 C ABI。这些由 `todo/plan-entries-in-tree` 负责，本计划只接根命令和 `--stage-in-tree`。
- 移除 `fs-ops`。它的普通路径行为保持不变；entry 行为由 `plan-entries-in-tree` 修改。
- 根级 `rola add`。
- Desktop preset 保持 `fs-ops`，不迁移到根命令。
- C ABI 新增路径操作接口；本轮只改 CLI 和 Desktop 的 opslog 读取。

## Revisions

| Date       | Base    | What changed                                                                                                |
| ---------- | ------- | ----------------------------------------------------------------------------------------------------------- |
| 2026-12-07 | 17d3108 | First draft from the IDEA, with current-code findings and open questions.                                   |
| 2026-12-07 | 17d3108 | Q1-Q18 confirmed; Q19 left open as the tree-shape gate.                                                     |
| 2026-12-11 | ea95549 | Aligned with `plan-entries-in-tree`. Entry and plain file split; `--keep-uuid`; U/V journal; Q19 kept open. |

## Resolved questions

- Q1：跨形态按 entry 和普通文件两条路。entry 的 `cp` 源侧保持、目标侧创建记录；entry 的 `mv` 源侧移除、目标侧创建记录；普通文件仍按工作树新增或丢失处理，普通文件 `mv` 向 stderr 输出警告。entry 移动不警告。Q18 已定。
- Q2：`tree rm` 保持当前行为，默认删除工作树，`--cached` 只暂存。`rola rm --stage-in-tree` 用 `cached: true` 暂存删除。
- Q3：普通文件默认只做工作树操作，只有显式 `--stage-in-tree` 才暂存；entry 变化由 `fs-ops` 记录，不受这个默认影响。
- Q4：flag 只用 `--stage-in-tree`，不加 `--stage` 短别名。
- Q5：单文件到单文件的 `cp` 保持创建新条目，历史从源版本开始。tree entry 到单文件创建 Layout 条目，默认新 uuid；树内普通文件到单文件仍是纯文件创建。
- Q6：`fs-ops` 的普通路径行为保持，不标 advanced，不打印废弃警告；entry 行为由 `plan-entries-in-tree` 修改；Desktop preset 不迁移。
- Q7：根级 `rm` 沿用现状，不加 `--dry-run`，不默认确认；`opslog` 和 `undo` 是安全网。
- Q8：支持目录递归和整棵树。`.rola-tree` 树根按 Layout 条目处理，父树不为树根暂存；嵌套 `.rola-tree` 是独立 Layout 条目；tree target entry 是父树的 entry，不是独立树。
- Q9：跨工作区 `mv` 的 `--stage-in-tree` 在源 Workspace 和目标 Workspace 各写一条 journal，两侧分别暂存。
- Q10：`--stage-in-tree` 的暂存写进 journal，作为一次操作由 `undo` 一起回退。新增 `Effect::TreeStaged`，记录暂存结构、冲突和 U/V 记录的前后状态。
- Q11：根命令和 `fs-ops` 都用 `cp` / `mv` / `rm` 作为 journal 名；`--json` 采用 IDEA 的 `command` / `stage_in_tree` / `effects` 形状。Desktop 同时识别新旧日志名。
- Q12：`--stage-in-tree` 与 `--allow-destroy-workspace` 互斥，同时给出时直接拒绝。
- Q13：根命令复用 `EC_ERR_FS_OPS_ARGUMENT` 和 `EC_ERR_FS_OPS_FAILED`，不新增退出码。
- Q14：`fs-ops` 不接受 `--stage-in-tree`，只有根命令有；`fs-ops` 的普通路径保持低层，entry 行为由 `plan-entries-in-tree` 修改。
- Q15：采用计划里的最终中英文文案。成功结果复用 `fs_ops.result_two` / `result_one` 再追加暂存句；部分失败、普通文件跨形态警告和四个新错误使用 `## User-facing text` 的文本。
- Q16：文件与 Layout 效果先写进 journal，再暂存；entry 变化由 `fs-ops` 记录并进 `TreeStaged`；暂存失败时保留 journal，用户可以 `undo` 已写入的部分。
- Q17：`--stage-in-tree` 拒绝删除树根或包含树根的目录，因为 `.rola-tree` 和暂存区无法完整恢复。整棵树的 `cp` / `mv` 仍然支持。
- Q18：tree entry 到单文件不是纯文件创建。`mv` 移除 entry 并创建 Layout 条目，uuid 不变；`cp` 创建 Layout 条目，默认新 uuid，`--keep-uuid` 保持源 uuid；tree target 写 `.rola-tree`、baseline 和 local id。树内普通文件到单文件仍是纯文件创建，不创建条目。
- Q20：根 `cp` 提供 `--keep-uuid`，语义复用 `fs-ops cp --keep-uuid`；树外到树外报错。`mv` 不提供该 flag，始终保持 uuid。

## Open questions

- Q19：确认目前的 tree 形态是否定型。本计划会同时改树内路径、嵌套树、暂存和 journal；如果 tree 的目录、条目或暂存模型还会重构，实施后 tree 的重构面会成倍变大。Q19 不解决，不应进入 `work`。
