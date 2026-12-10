---
id: R8
status: open
severity: low
area: app/cli/rola/src/cmd_track.rs, app/cli/rola/src/tree/cmd_tree_desc.rs
verified-on: 17d3108e
date: 2026-12-07
---

# R8 track 成功后 `.rola/EDITING.md` 仍然保留

## 结论

仍存在。`track` 写入 `.rola/EDITING.md`，读回后不会删除。成功记录后文件仍然在，里面留下最后一次编辑的内容和说明注释。

## 复现

在 `D:\rorolala-test\omg-ws` 查看 `.rola/EDITING.md`，内容为：

```text
# 将以 `catilgrass` 的身份追踪文件 `README.md`，请留下消息
```

报告里的例子还带着上一次的消息：

```text
ok
# 将以 `catilgrass` 的身份追踪文件 `ok`，请留下消息
```

这是更早一次编辑留下的文件，本次运行没有改写它。

## 根因

`app/cli/rola/src/cmd_track.rs:625-655` 的 `edit_messages`：

1. 用 `fs::write` 写入模板。
2. 打开编辑器。
3. 用 `fs::read_to_string` 读回。
4. 解析并返回消息。

成功返回前没有 `fs::remove_file`。错误路径和“写空内容中止”的路径也没有删除。`app/cli/rola/src/tree/cmd_tree_desc.rs:110-130` 使用同一个 `WORKSPACE_EDITING_PATH`，同样只写不删。

常量 `WORKSPACE_EDITING_PATH` 在 `utils/constants/src/lib.rs:35-42` 中被导出给 C ABI，但桌面端没有读取它，当前的写入方只有这两个命令。

## 影响

- `.rola/` 下留下过期的消息文本，用户会误以为它是待记录的内容。
- 消息可能包含不适合留在工作区的项目信息。
- 下一次 `tree desc` 会覆盖它，所以不会影响功能，但会让状态目录变脏。

## 建议

在成功读回并解析后删除 `.rola/EDITING.md`。中止和失败路径需要单独决定：

- 如果希望用户重开编辑器时恢复上次输入，保留失败路径的文件，并在帮助里说明它是草稿。
- 如果它只是临时缓冲，所有路径都删除，或在编辑器关闭后立即删除。

`tree desc` 使用同一个文件，建议一起改，避免两个命令对同一个路径的生命周期有不同约定。

## 核实方式

- 读取 `omg-ws` 的 `.rola/EDITING.md`，确认文件存在且内容与报告一致。
- 阅读 `edit_messages`、`tree_desc` 和 `WORKSPACE_EDITING_PATH` 的使用点，确认没有删除调用。
- 没有运行 `track` 或 `tree desc`。
