---
id: R2
status: open
severity: high
area: app/cli/rola/src/cmd_cut.rs, app/cli/rola/i18n/cmd_cut.yml, src/write/cut.rs
verified-on: 17d3108e
date: 2026-12-07
---

# R2 cut 默认输出没有给出新 UUID

## 结论

仍存在。`cut` 默认消息只给出新 version 的哈希（`%{to}`），新的 UUID 只在 `--keep-uuid` 的消息里出现。`CutOutcome` 已经持有 `uuid`，默认分支没有使用它。

## 复现

报告中的步骤：

```sh
rola fs-ops cp fine/ok fine/legacy
# 让 fine/legacy 有可截断的历史后：
rola cut fine/legacy <目标版本短哈希> --offline
```

实际输出：

```text
已在 `V1 (e45161b)` 处裁切 `fine/legacy`：新文件记录 `ab10b531...`，保留了 2 个版本
```

`ab10b531...` 是新的 version 哈希。新的 UUID 需要再运行 `rola entries` 才能看到，报告里的示例为 `0dfdbe05-3094-497a-a42c-a67f1c643e96`。

`--keep-uuid` 的输出则同时给出 UUID 和版本：

```text
`e9612605-fd7e-4517-8a19-54088fdfdb95` 现在记录 `91372df0...`，保留了 1 个版本，已与保险库分叉
```

## 根因

`app/cli/rola/src/cmd_cut.rs:316-333` 在两个消息之间选择：

- `keep_uuid` 为真时使用 `cut.result_kept_uuid`，参数含 `uuid` 和 `to`。
- 默认使用 `cut.result`，参数只有 `file`、`point`、`to`、`count`。

`src/write/cut.rs:42-55` 的 `CutOutcome` 同时有 `to`（裁切后的 version）和 `uuid`（裁切后的 `Uuid`），所以默认消息只是没有把 `uuid` 传进去。

## 影响

`cut` 改变文件身份，新 UUID 是这次操作最关键的返回值。用户默认拿不到它，必须再查一次 `entries`，脚本也不得不解析两次输出。

## 建议

让默认消息同时给出新 UUID 和新 version，并把两者的名字写清楚，避免“新文件记录”同时指 UUID 和 version。例如：

```text
已在 V1 (e45161b) 处裁切 fine/legacy：新 UUID 0dfdbe05-...，版本 ab10b531...，保留 2 个版本
```

需要修改 `app/cli/rola/i18n/cmd_cut.yml` 的 `cut.result`，中英文都要改。`cut.result_kept_uuid` 可以保留“已与保险库分叉”的说明。若接口负责人希望默认与 `--keep-uuid` 共用一条消息，也需要先确认文案形状。

## 核实方式

- 阅读 `cmd_cut.rs` 的消息分支和 `CutOutcome` 的字段。
- 没有在实际工作区运行 `cut`，因为该命令会写入 Layout、版本和文件。行为由代码路径直接确认。
