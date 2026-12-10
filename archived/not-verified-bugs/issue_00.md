---
id: index
status: reference
verified-on: 17d3108e
date: 2026-12-07
---

# 核实索引与环境

## 环境

- 代码：`17d3108e`，分支 `wip/retrack-result`，与 `main` 同提交。
- 运行：`build/bin/rola.exe`。它的 `--version` 仍显示 `b832acf`，因为该构建早于 `c2e688ac` 的提交；它的运行时行为包含 `c2e688ac` 的版本哈希改动。代码结论以 `17d3108e` 为准。
- 工作区：`D:\rorolala-test\omg-ws`。只运行了 `status`、`vcs-index ls-versions`、`tree refs`、`tree ls-tree`、`layout entries`、`layout ls` 等只读命令。
- 没有运行 `track`、`retrack`、`cut`、`tree set-refs` 等会写入 Layout、版本或文件的命令。相关结论来自代码路径。

## 索引

| 文件        | 报告编号 | 结论                                             | 严重度 |
| ----------- | -------- | ------------------------------------------------ | ------ |
| `issue_01.md` | R1       | 仍存在，版本链的版本哈希标签错位                 | 中     |
| `issue_02.md` | R2       | 仍存在，`cut` 默认消息缺新 UUID                  | 高     |
| `issue_03.md` | R3       | 仍存在，`ls-versions --json` 缺 version 哈希     | 中     |
| `issue_04.md` | R4       | 已修复，原矛盾不再复现                           | 中     |
| `issue_05.md` | R5       | 部分为文档与 UX，`5.4` 有真实解析缺口            | 中     |
| `issue_06.md` | R6       | 当前模型的设计结果，待决定是否支持目录 key       | 低     |
| `issue_07.md` | R7       | 仍存在，树的持有文案仍说“文件”                 | 低     |
| `issue_08.md` | R8       | 仍存在，`.rola/EDITING.md` 不清理                | 低     |
| `issue_09.md` | UX1      | 仍存在，`??????? *` 没有解释                     | 低     |

## 需要接口决定

- R1：合并进来的变体行显示基础版本哈希还是变体哈希。
- R3：JSON 字段名用 `hash` 还是 `version_hash`。
- R4：`retrack` 是否接受 variant 哈希。
- R5：裸 `Uuid` 是否回看引用；`refs[].current` 是否改名。
- R6：`ls-tree` 是否提供目录节点 key。
- UX1：`status` 的树脏判断以基线还是 Layout 记录版本为准。

## 已确认不是缺陷

- R4 的原问题已由 `c2e688ac` 修复。
- `5.6` 的 fork 流程是当前 `--fork` 与目标互斥设计的用法。
- R6 的 `-` 来自 `TreeStructure` 不保存目录节点 key，是模型选择，不是打印遗漏。
- `5.1` 中“同一个 UUID 只保留一个名字”只适用于 `current` 与引用之间，不适用于两个普通引用。
