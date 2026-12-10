---
id: R5
status: open
severity: medium
area: app/cli/rola/src/tree/cmd_tree_refs.rs, app/cli/rola/src/tree/cmd_tree_set_refs.rs, src/tree_refs.rs, src/write/retrack.rs
verified-on: 17d3108e
date: 2026-12-07
---

# R5 树引用的语义、作用域和状态

## 结论

R5 是一组观察，不是一个缺陷。`5.2`、`5.3`、`5.5` 是展示和字段命名问题，`5.4` 是真实的解析缺口，`5.1` 需要修正文档里的模型描述，`5.6` 是可用流程，不是 bug。

## `5.1` 一个 UUID 只有一个名字的说法不准确

引用指向树的 `Uuid`，不指向版本。`src/tree_refs.rs:1-12` 写明这一点：引用旁的缓存对象是该 `Uuid` 当前记录的版本，`track` 后由 `update_cached_version` 跟随（`src/write/track.rs:2376`）。

`set-refs` 写入的是 `refs/<名字>`，同名引用会被替换，不同名的引用可以同时指向同一个 `Uuid`（`src/tree_refs.rs:344-362`）。报告里 `root-lab` 消失，是因为它是 `info/tree/current` 的待用名，不是 refs 下的引用。`tree refs` 在某个引用或上游条目命名了根树后隐藏 `current`（`app/cli/rola/src/tree/cmd_tree_refs.rs:115-135`）。

建议在 `tree set-refs` 的帮助和书里写明：

- 引用是树身份的名字，不是版本标签。
- 同名引用会被移动到新目标，不同名引用可以并存。
- 引用指向 `Uuid`，它的缓存版本随 `track` 前进。
- `current` 是首次同步前给根树预留的名字，不是普通引用。

## `5.2` 子树里仍然列出工作区级引用

`tree refs` 总是读工作区根目录的 `refs`（`app/cli/rola/src/tree/cmd_tree_refs.rs:105-109`），不读当前目录，也不区分作用域。在 `D:\rorolala-test\omg-ws\fine` 运行 `rola tree refs`，仍然输出工作区级的 `main`：

```text
名称  UUID      版本
main  b08e4908  44aa2fd
```

建议至少输出一行范围说明，例如“工作区根树的本地名字”。要不要在子树上下文隐藏该命令，需要接口负责人决定。报告建议的 `local / missing / current` 状态列也需要先定义每个状态的含义。

## `5.3` current 文件在引用命名后仍然存在

`info/tree/current` 的内容不会被删除，`tree_refs::current` 的文档说明它“不再需要而不是错误”（`src/tree_refs.rs:189-199`）。`tree refs` 只在没有引用、也没有上游条目命名根树时列出 `current`（`app/cli/rola/src/tree/cmd_tree_refs.rs:115-135`）。

在 `omg-ws` 中，`.rola/info/tree/current` 的内容是 `omg`，而 `tree refs` 只列 `main`。这符合当前代码的设计，但用户看不到 `current` 的状态。建议要么在 `tree refs` 中把 `current` 标成 `pending` 或 `stale`，要么在帮助中说明它为什么被隐藏。

## `5.4` 旧 UUID 不能通过引用解析

`retrack` 的目标解析顺序在 `src/write/retrack.rs:3140-3203`：先按名字精确匹配引用，再读步数、版本号、`Uuid`、哈希和路径。一个裸 `Uuid` 进入 `EntryTarget::Uuid` 后，只在本地 Layout 和已取回的保险库布局里查找（`src/write/retrack.rs:1851-1863`），不会回看引用。

`--fork` 后，本地 Layout 的根条目换了新 `Uuid`，旧 `Uuid` 只留在引用文件里。此时 `retrack . <旧 UUID>` 得到 `retrack.err_entry_unknown_uuid`（`app/cli/rola/i18n/cmd_retrack.yml:262-268`），而 `retrack . <引用名>` 成功，因为引用名走 `EntryTarget::Ref`，会用到引用里的缓存版本。

建议二选一：

- 在 `Uuid` 不在任何布局里时，查找引用表；引用里记录的 `Uuid` 命中后，按引用的缓存版本处理。
- 保持当前行为，但在错误帮助里提示“这个 `Uuid` 可能只在一个本地引用里，试试 `rola tree refs` 并用引用名”。

这需要接口负责人确认是否把引用纳入 `Uuid` 的解析范围。

## `5.5` JSON 的 `refs[].current` 不是在说 head

`StatusRef.current` 的注释写明它表示“待用的 `current` 名字，而不是引用”（`app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:496-505`）。在 `omg-ws` 运行 `status main --json-pretty`，`main` 指向的版本就是当前最高版本，但 `current` 是 `false`：

```json
"refs": [
  {
    "name": "main",
    "version": "44aa2fd6bdf1565a11d6a61bceadd0b860e6b60f1727f950861ee5bff8bf8862",
    "current": false
  }
]
```

报告的判断正确。建议把字段改名为 `pending_current` 或 `is_pending_name`，或者在 JSON 文档里写清楚它只区分 `current` 文件与普通引用。改名会破坏现有 JSON，需要接口负责人决定。

## `5.6` 分支 recipe 是当前可用流程

`--fork` 与目标互斥（`app/cli/rola/src/cmd_retrack.rs:247-252`，错误文案 `retrack.err_fork_target`），所以报告里的四步流程是当前设计的用法：

```sh
rola retrack . <旧版本哈希>
rola retrack . --fork --set-name <分支名>
rola retrack . <原引用名>
rola retrack . <原版本哈希>
```

这不是 bug。若这段流程常用，建议写进 `retrack` 的帮助或书中，并把“先 retrack 到目标版本，再 fork”写清楚。

## 核实方式

- 阅读 `src/tree_refs.rs`、`cmd_tree_refs.rs`、`cmd_tree_set_refs.rs` 和 `src/write/retrack.rs`。
- 在 `D:\rorolala-test\omg-ws` 运行只读命令 `tree refs`、`status main --json-pretty`，并从 `omg-ws/fine` 运行 `tree refs`。
- 没有运行 `set-refs`、`retrack` 或 `--fork`，因为这些命令会写入工作区。
