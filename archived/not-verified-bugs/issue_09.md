---
id: UX1
status: open
severity: low
area: app/cli/rola/src/graph.rs, app/cli/rola/src/cmd_status.rs
verified-on: 17d3108e
date: 2026-12-07
---

# UX1 `??????? *` 没有解释

## 结论

仍存在。`status <路径>` 在判定目标是“正在编辑”时，会在链顶画一行 `??????? * (LOCAL:...) ???: ???`，但没有任何提示说明 `???????` 和 `*` 的含义。

报告里的“内容与版本存储一致，track 空操作，retrack 说未记录改动，align --restore 后消失”这一组现象没有在当前环境复现。已确认的是视觉解释缺失，以及 `status` 与 `track`、`retrack` 判断树是否脏的口径不同。

## 复现与代码路径

`app/cli/rola/src/graph.rs::mood` 在 `TopKind::Editing` 或存在待合并变体时返回 `Editing`/`Joining`（`app/cli/rola/src/graph.rs:265-276`）。`rows` 为它插入一行：

- 版本列和 variant 列都是 `???????`（`app/cli/rola/src/graph.rs:135-157`）。
- 创建者和消息是 `???`。
- `render_row` 在 mood 行画 `*`（`app/cli/rola/src/graph.rs:883-885`）。

`app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:535-599` 的 `hints` 只画来源、持有状态和待合并变体，没有为 `Editing` 增加提示。`cmd_status.yml` 也没有对应的说明键。

## 口径不一致

`app/cli/rola/src/cmd_status.rs::editing` 对树的判断顺序是：

1. `tree.pending()`，看暂存区是否有内容、描述或冲突。
2. 读基线结构 `baseline_structure`。
3. `tree.scan` 扫描工作树。
4. 比较基线与扫描结果（`app/cli/rola/src/cmd_status.rs:1142-1181`）。

`track` 的树提交在没有暂存内容且已有记录版本时直接空操作（`src/write/track.rs:2419-2429`），随后用记录版本与结构比较（`src/write/track.rs:2447-2456`）。`retrack` 用 Layout 的记录版本、暂存区和扫描结果判断是否脏（`src/write/retrack.rs:2571-2598`）。

因此，当树基线、Layout 记录版本和工作树三者不一致时，三个命令可能给出不同答案：`status` 说正在编辑，`track` 空操作，`retrack` 说有未记录的改动。`align --restore` 会重写基线（`src/write/align.rs:1825-1828`），这与报告里“align --restore 后消失”的现象一致。

## 影响

用户看到 `*` 无法判断是需要 `track`、`tree add`、`retrack` 还是 `align --restore`。如果 `status` 的判断还与其他命令不一致，用户会先做错一步。

## 建议

1. 先统一树是否脏的判断：`status` 应比较 Layout 的记录版本与扫描结果，或在 Layout 版本变化时更新基线。这样 `status`、`track`、`retrack` 对同一状态给出同一答案。
2. 给 `Editing` 行增加提示，中英文各一条：

   ```text
   zh-CN: 工作树与记录版本不一致，可尝试 `rola align <路径> --restore`
   en: The worktree differs from the recorded version. Try `rola align <PATH> --restore`.
   ```

   提示要区分 `Joining` 行，后者已经有待合并的说明。

3. 如果 `???????` 是刻意保留的占位符，在 `status --help` 或书中解释它代表未记录的编辑行。

## 核实方式

- 阅读 `graph.rs::mood`、`rows`、`render_row` 和 `cmd_vcs_index_lookback.rs::hints`，确认没有解释文本。
- 阅读 `cmd_status.rs::editing`、`src/write/track.rs::commit_tree` 和 `src/write/retrack.rs` 的树脏判断，确认三处口径不同。
- 没有复现报告里的完整状态组合，因此根因的第一条建议需要一次针对性的复现后再实现。
