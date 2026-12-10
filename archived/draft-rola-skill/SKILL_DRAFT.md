---
name: rola-about
description: 当你看到 rola、rorolala 等字样时，加载它以了解 rola
---

为中文草稿

# 介绍

`ROLA` 是为美术资产管理准备的集中式版本控制，分为 `Git 托管式`、`工作区式`、`根树式`，下面向你介绍如何区分它们

## Git 托管式

`ROLA` 的素材声明会放在 `rola.toml`，就像 `Cargo.toml`，而实际生成的用于复现的清单则放在 `rola.lock`，类比 `Cargo.lock`，用 `git-rola` 来操作它们。

典型结构：

```
.git/
.rola/
rola.toml
rola.lock
```

如果没有 `.rola/`，说明这个区域没有被初始化，使用 `git rola init` 来初始化。

## 工作区式

这是 `ROLA` 最经典的模式，它没有可复现的整体结构 —— 每个文件单独管理。

如果你没看见根目录有任何 `.git/`、`rola.toml` 或者 **根树（Root-Tree）**模式下才会在根目录创建的 `.rola-tree/` 目录，那么它就是该模式。

### 状态查询

使用 `rola status` 查看当前状态（`= git status`）

使用 `rola status <FILE>` 查看文件的日志 (`= git log`)

### 版本管理

使用 `rola track <FILE> --message "Message"` 来追踪版本 (`= git commit -m "Message"`)

使用 `rola align` 来处理 `rola status` 中提到的 "Structural Changes"

也可以用 `rola align <FILE> --restore` 来还原内容

### 所有权

使用 `rola hold <FILE>` 或 `rola giveup <FILE>` 来 **联网** 管理文件的所有权，它们将决定你 **是否可以正确操作文件**

### 同步

使用 `rola sync` 来同时完成 “获取落后版本”、“上传并推进领先版本”，可以用 `rola sync --up-only` `rola sync --down-only` 来控制方向

### 移动、复制文件

若操作本地文件，请使用 `rola fs-ops <cp|rm|mv> <A> [B]` 系列命令，它们将才操作文件的同时自动管理本地状态，避免时候 `rola align`

若操作远程文件，请使用 `rola layout path move|remove <A> [B] --layout=truth@origin` 来联网操作

对于远程删除，最好使用 `rola layout path remove <A> --soft`，它只是将文件归档，这样可以给文件一定的缓冲期，不至于被错误 GC

## 根树式

当你同时在根目录看见 `.rola/` 和 `.rola-tree/` 时，说明这是一个根树工作区：整个目录被作为一棵树管理，它拥有类似 Git 的感觉，但有所不同，在这里，整个工作区只有一个名为 "." 的树文件：

| ROLA                                           | GIT                                 |
| ---------------------------------------------- | ----------------------------------- |
| `rola tree add <FILE>`                         | `git add <FILE>`                    |
| `rola tree rm <FILE>`                          | `git rm <FILE>`                     |
| `rola tree reset`                              | `git reset`                         |
| `rola status`                                  | `git status`                        |
| `rola status .`                                | `git log`                           |
| `rola track . --message "Summary"`             | `git commit -m "Message"`           |
| `rola tree write-desc <Description>`           | **编写第2行及以后的 Commit Msg**    |
| `rola retrack . <VERSION>`                     | `git reset --hard <REF>`            |
| `rola retrack . <VERSION> --only-index`        | `git reset --soft <REF>`            |
| `rola retrack . <UUID>`                        | `git checkout <BRANCH>`             |
| `rola retrack . --fork --set-name <NEW_TEMP_>` | `git checkout -b <NEW_BRANCH_NAME>` |
| `rola hold                                     | giveup .`                           | **ONLY ROLA** |
| `rola sync --up-only                           | --down-only`                        | `git push     | pull` |

# 一些注意事项

1. `ROLA` 的 `track message` 长度仅为 `256` 字符，比 `Git` 短的多

2. `ROLA` 远程每个条目都是一个 DAG 版本链，类比到 `Git`，就是远程有按文件数量的 分支数
3. `ROLA` 在经典模式下，本地每个文件都是按照 UUID 和上游关联的，所以上游的路径移动不会影响本地移动
4. 本地文件系统的结构和记录的不一致，`rola status` 会报 "结构性变更"，这需要你 `rola align` 处理它们
5. 如果离线，请显式使用 `--offline` 来执行部分联网命令，它们会切换到本地缓存提供数据源
6. 多 `rola fetch` 以保持状态最新
7. 只要不是你主动在其他机器变更了某个 UUID 的所有权，或者管理员干预，你的所有权就是稳定的，可以相信本地 **持有的** 是真的持有
