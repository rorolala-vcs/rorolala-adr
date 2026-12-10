---
id: R7
status: open
severity: low
area: app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs
verified-on: 17d3108e
date: 2026-12-07
---

# R7 树条目被描述成“文件无人持有”

## 结论

仍存在。`status <树>` 的说明行走同一个 `holder_words`，无论目标是文件还是树，都会用 `status.holder_nobody` 的“文件无人持有”。

## 复现

```sh
rola status fine/tree-toy
```

树条目无人持有时输出：

```text
文件无人持有
```

同一句也用于普通文件，所以文件场景下没有错误。问题只出现在目标是一棵树时。

## 根因

`app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:699-705` 的 `holder_words` 只看 `Standing.holder`：

```rust
standing.holder.as_ref().map_or_else(
    || t!("status.holder_nobody").trim().to_owned(),
    |holder| t!("status.holder_held", holder = holder).trim().to_owned(),
)
```

`Standing` 没有条目类型字段（`app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:407-428`），所以这段代码不知道目标是文件还是树。`app/cli/rola/i18n/cmd_status.yml:59-65` 的中英文都把 no-holder 固定为“文件”。

## 影响

用户会把树当成文件，误解“文件无人持有”是在说树里的某个文件，而不是树条目本身。

## 建议

最小改动是把 `status.holder_nobody` 改成中性说法，例如中文“条目无人持有”、英文 “The entry is held by nobody”。`status.holder_held` 也建议同步改成中性说法，避免只有 no-holder 分支被改。

如果希望区分文件与树，需要把 `Layout` 条目的 `kind` 传进 `Standing`，再按类型选择文案。这个改动会影响 `Standing` 的 JSON 形状，需要接口负责人确认。

## 核实方式

- 阅读 `holder_words`、`Standing` 和 `cmd_status.yml` 的对应键。
- 在 `D:\rorolala-test\omg-ws` 运行 `status main`，确认持有分支显示“你持有该文件”，说明同一段文字对树也使用了“文件”。
- 报告里的 no-holder 树没有在当前工作区复现，行为由代码路径确认。
