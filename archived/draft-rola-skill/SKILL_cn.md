---
name: rola-about
description: 当用户提到 `rola`、`rorolala` 或 RorolalaVCS，或工作区中存在 `.rola`、`rola.toml`、`rola.lock` 或 `.rola-tree` 时加载此 SKILL。它说明三种工作区形态，以及如何检查、记录、对齐、持有、同步和移动资源。
---

# 先检查程序

运行 `rola --version`。如果命令不存在，请告诉用户安装 RorolalaVCS。没有程序，其他步骤都无从谈起。

RorolalaVCS 是面向 PSD、PPT 等美术资源的集中式版本控制系统。**Vault** 是存放条目的共享远端。**Layout** 是把路径映射到条目的记录。`rola` 是命令行工具。

# 识别工作区形态

在选择命令之前，先读取工作区根目录。根目录属于三种形态之一。

| 根目录里有什么                                    | 形态         |
| ------------------------------------------------- | ------------ |
| `.git/` 和 `rola.toml`                            | Git 管理项目 |
| `.rola/` 和 `.rola-tree/`                         | 根树工作区   |
| 有 `.rola/` 但没有 `rola.toml` 或根 `.rola-tree/` | 逐文件工作区 |

Git 管理项目可能也包含 `rola.lock` 和 `.rola/`。当缺少 `.rola/`，或 Git 钩子没有带 `git-rola` 标记时，运行 `git rola init`；它会在需要时写入项目文件并安装钩子。

工作区内任何包含 `.rola-tree` 的目录都是一棵树，包括位于非树的根目录之下的目录。用 `rola tree ...` 来操作它。

# Git 管理项目

`rola.toml` 声明资源，类似 `Cargo.toml`。`rola.lock` 是生成出来的、可复现这些资源的清单，类似 `Cargo.lock`。`git-rola` 通过 `git rola ...` 及其安装的钩子，让声明、锁定文件和工作树保持同步。

典型项目结构：

```text
.git/
.rola/
rola.toml
rola.lock
```

项目自身的文件照常使用 Git。钩子会在 Git 改动之后让工作树保持同步。`git rola --help` 列出项目命令，包括 `git rola bring`，用于把一个 Vault 条目签入项目。

下面的逐文件和根树命令描述另外两种形态。

# 逐文件工作区

这是经典形态。每个文件都有自己的版本链和自己的上游条目。工作区本身不是一个受版本管理的对象。

## 检查树

- `rola status` 对照 Layout 和上游显示工作树状态，类似 `git status`。
- `rola status <PATH>` 从该文件的条目回溯查看，类似对单个文件执行 `git log`。

输出会为每处变更指明下一步命令：内容变更需要 `rola track`，结构变更需要 `rola align <PATH>`。

## 记录版本

- `rola track <PATH>... --message "MESSAGE"` 把文件记录到当前 Layout，类似 `git commit -m`。此形态没有暂存步骤；`track` 直接记录文件。
- `rola align <PATH> --delete` 确认一个丢失的条目已消失。
- `rola align <PATH> --rename` 确认读取时发现的移动。
- `rola align <PATH> --move <TO>` 断言一个读取时遗漏的移动。
- `rola align <PATH> --restore` 把路径恢复为 Layout 中命名的样子，并自行选择所需操作。

目录（包括 `.`）在 `--restore` 时作用于其下所有路径。

当 Layout 命名的某个路径在工作树中不存在时，`rola track` 会拒绝执行。先运行 `rola align <PATH>` 使树恢复到一致状态。

## 持有权

- `rola hold <PATH>...` 为本账号声明条目。
- `rola giveup <PATH>...` 释放本账号持有的条目。

这两条命令都会获取 Vault 的 Layout，并与 Vault 交换持有权，因此需要网络。除非传入 `--force`，否则 `rola track` 会拒绝记录其他账号持有的文件。不要用 `--force` 去覆盖其他账号的持有权。`rola status` 显示当前持有者。

## 同步

- `rola sync` 获取 Vault 的 Layout，然后拉取 Vault 领先的版本、推送本账号持有的版本。
- `rola sync --up-only` 和 `rola sync --down-only` 限制方向。
- `rola sync --dry-run` 打印计划而不做任何更改。

当文件在本地有改动，而 Vault 在此文件上领先时，写入任何内容前都会被拒绝。不会自动合并；同步前先处理本地副本。

## 移动、复制和删除

对受跟踪文件的本地更改，使用 `rola fs-ops`。它同时更新文件和 Layout，之后无需再运行 `rola align`。

```sh
rola fs-ops mv <FROM> <TO>
rola fs-ops cp <FROM> <TO>
rola fs-ops rm <PATH>
```

受跟踪文件的副本是一个带有新 UUID 的新条目。它从源版本开始，因此内容和历史一致；之后的版本属于它自己。它是独立的条目，不是源的另一个分支。

更改 Vault 自身的 Layout，使用 `rola layout path`。这些命令编辑 Vault 的 Layout，通常需要连接 Vault；`--offline` 将其限定在本地副本。

```sh
rola layout path move <FROM> <TO> --layout truth@origin
rola layout path remove <PATH> --layout truth@origin
```

`origin` 是默认的 Vault 名称。请使用项目绑定的名称。

远端删除优先使用 `--soft`。它把路径移到 UTC 下的 `@/removed/<date>/`，这样条目保留下来，读起来像是已被弃用而非消失。

```sh
rola layout path remove <PATH> --soft --layout truth@origin
```

# 根树工作区

当 `.rola/` 和 `.rola-tree/` 位于工作区根目录时，整个根目录就是一棵树。工作区有一个树条目，名为 `.`。

| ROLA                                             | Git                        |
| ------------------------------------------------ | -------------------------- |
| `rola tree add <PATH>`                           | `git add <PATH>`           |
| `rola tree rm <PATH>`                            | `git rm <PATH>`            |
| `rola tree reset`                                | `git reset`                |
| `rola status`                                    | `git status`               |
| `rola status .`                                  | `git log`                  |
| `rola track . --message "MESSAGE"`               | `git commit -m "MESSAGE"`  |
| `rola tree write-desc <TEXT>`                    | 提交信息首行之后的主体部分 |
| `rola retrack . <VERSION>`                       | `git reset --hard <REF>`   |
| `rola retrack . <VERSION> --only-index`          | `git reset --soft <REF>`   |
| `rola retrack . <UUID>`                          | `git checkout <BRANCH>`    |
| `rola retrack . --fork --set-name <NAME>`        | `git checkout -b <BRANCH>` |
| `rola hold .` 或 `rola giveup .`                 | 仅 ROLA                    |
| `rola sync --up-only` 或 `rola sync --down-only` | `git push` 或 `git pull`   |

`rola tree desc` 在编辑器中编写描述；`rola tree write-desc` 不经过编辑器直接编写。描述是版本信息的主体，位于摘要行之后。

# 适用于所有形态的规则

1. 在逐文件工作区中，对受跟踪文件的本地移动、复制和删除使用 `rola fs-ops`。它同时更新文件和 Layout。
2. 在逐文件工作区中，文件的身份是其 UUID。Vault 上的路径移动不会改变本地文件所跟踪的条目。
3. 每个 Vault 条目都有自己的版本链。在逐文件工作区中，这意味着每个文件一条链，类似 Git 中每个文件一个分支。
4. `rola track` 最多接受 256 字节的信息。中文信息每个字符占多个字节，因此请保持简短。
5. 在工作区中，当文件系统与 Layout 不一致时，`rola status` 会报告结构变更。在 `rola track` 之前运行 `rola align <PATH>`。
6. 当机器没有网络时，传入 `--offline`。能基于本地副本运行的命令会照常运行；需要 Vault 的命令则会报错退出。
7. 读取上游状态前，运行 `rola fetch` 刷新 Vault Layout 的本地副本。
8. 持有权归属于本账号，除非你从其他机器更改，或管理员介入。信任 `rola status` 在本地报告的持有权。
9. 脚本读取 `--json` 或 `--format`。默认为人类可读的输出，可能会变化。

# 了解更多

`rola docs --search <TEXT>` 搜索内置手册。手册为英文。当只有一个条目匹配时，命令会打印它。捕获输出时加上 `--no-pager`：

```sh
rola docs --search --no-pager <TEXT>
```

`rola docs <ARTICLE>` 打印一篇指定文章。本 SKILL 未覆盖的概念可用它查询。
