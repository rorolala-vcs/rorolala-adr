# rola 0.5.0 离线测试记录

- 环境：Windows，`rola 0.5.0 (3191a5a)`，单文件工作区 `omg-ws`
- 方式：服务器离线，以 `--offline` / 本地命令为主
- 说明：以下按影响程度排序。标记为“观察”的项目不一定是 bug，但容易造成误解。

## 摘要

| 编号 | 区域             | 问题                                                                        | 影响 |
| ---- | ---------------- | --------------------------------------------------------------------------- | ---- |
| R1   | tree             | `status .` / `status <tree>` 的人类视图把所有树版本都显示成第一个版本的哈希 | 中   |
| R2   | cut              | 默认裁切只报告新 version 哈希，不报告新 UUID                                | 高   |
| R3   | vcs-index        | `ls-versions --json` 缺少 version 自身哈希                                  | 中   |
| R4   | status / retrack | 文件历史显示 variant 哈希，`retrack` 只认 version 哈希，报错无提示          | 中   |
| R5   | tree refs        | 引用语义与展示容易误解（按 UUID 命名、跟随身份、作用域、状态缺失）          | 中   |
| R6   | tree             | `ls-tree` 的目录条目把子节点 key 显示成 `-`                                 | 低   |
| R7   | status           | 树的条目被描述成“文件无人持有”                                              | 低   |
| R8   | workspace        | `.rola/EDITING.md` 在 `track` 成功后仍保留消息编辑残片                      | 低   |
| UX1  | status           | `??????? *` 视觉状态没有任何解释                                            | 低   |

---

## R1. 树历史的人类视图重复版本哈希

**复现（子树）**

```sh
mkdir -p tree-toy/nested
printf 'alpha\n' > tree-toy/a.txt
rola tree init tree-toy
cd tree-toy
rola tree add .
rola track . --message "tree v1"

printf 'alpha v2\n' > a.txt
printf 'delta\n' > nested/d.txt
rola tree add .
rola track . --message "tree v2"

rola status .
```

**实际**

```text
d2376f9 o (LOCAL:tree-toy) catilgrass: tree v2
d2376f9 o catilgrass: tree v1
```

**期望**

第一行应显示 v2 的版本哈希（或对应的 variant 哈希），不能复用 v1 的短哈希。

**附注**

`rola status . --json-pretty` 的 `version_hashes` 是正确的：

```json
"version_hashes": {
  "0": "d2376f9c2df120c452b1919c2431f3ec216df393942014cee0813806ef8e7549",
  "1": "b5cb5a6de587118102e993d412cd3a66a3441a5764ab2415d8458319936cb30c"
}
```

根树（`tree init . --set-name … --force`）同样复现：v1 `9a24921…`、v2 `d433485…`，人类视图两行都显示 `9a24921`。

**可能原因**

`levels[].number` 是“基础版本号”，不是“该层版本号”。树历史渲染若用 `number` 去查 `version_hashes`，第二层会查回第一层。建议按实际版本序号渲染，或直接显示每层 variant 哈希。

---

## R2. `cut` 默认输出没有给出新 UUID，且把 version 哈希称作“新文件记录”

**复现**

```sh
rola fs-ops cp fine/ok fine/legacy
# 让 fine/legacy 有可截断的历史后：
rola cut fine/legacy <目标版本短哈希> --offline
```

**实际**

```text
已在 `V1 (e45161b)` 处裁切 `fine/legacy`：新文件记录 `ab10b531…`，保留了 2 个版本
```

`ab10b531…` 是新的 **version** 哈希；实际新 UUID 需要再跑 `rola entries` 才能看到（示例为 `0dfdbe05-3094-497a-a42c-a67f1c643e96`）。

**对比**

`--keep-uuid` 时会同时给出 UUID 和版本：

```text
… `e9612605-fd7e-4517-8a19-54088fdfdb95` 现在记录 `91372df0…`，保留了 1 个版本，已与保险库分叉
```

**建议**

统一为类似：

```text
已在 V1 (e45161b) 处裁切 fine/legacy：新 UUID 0dfdbe05-…，版本 ab10b531…，保留 2 个版本
```

`cut` 是身份手术，新 UUID 比版本哈希更关键。另：`cut` 接受短 version 哈希，这部分体验没问题。

---

## R3. `vcs-index ls-versions --json` 缺少 version 哈希

**复现**

```sh
rola vcs-index ls-versions --json-pretty
```

**实际**

每条记录只有 `version_num`、`version.variant` 和 `variant` 对象，没有 version 自身的哈希：

```json
{
  "version_num": 2,
  "version": { "variant": "c4c5ef47…" },
  "variant": { "storage_hash": "…", "base_version": "…" }
}
```

人类表格里有“版本”列，但 JSON 没有对应字段。脚本无法从 variant 映射回 version，只能解析人类输出或试错。

**建议**

增加类似 `"version": { "hash": "…", "variant": "…" }`，或顶层 `"version_hash"`。

---

## R4. variant 哈希与 version 哈希在 `status` / `retrack` 之间不一致

**复现**

```sh
rola status fine/ok
# 显示 21e2d96 …（variant 哈希）

rola retrack fine/ok 21e2d96792ab0732fe3169ff3d5a91ba0f49d94c47781a30109064d6da6daaaf
```

**实际**

```text
Error: `21e2d967…` 不是本索引中的版本
Help: 请给出 版本 的哈希，`rola status <路径>` 会打印它
```

但 `status` 打印的其实是 variant 哈希；真正的 version 在 `entries` / `vcs-index` 里。

**重要澄清**

短 **version** 哈希是可用的，例如：

```sh
rola retrack fine/ok b3c6af6
# 路径 fine/ok 已处于 V1 (b3c6af6)（内容已切换）
```

所以问题不是“短哈希不支持”，而是“variant 与 version 两套 ID 缺少提示”。

**建议**

- 错误信息区分“这是 variant，不是 version”，或直接解析 variant 到对应 version；
- 或让文件 `status --json` 也提供 `version_hashes`（树的 JSON 已有）。

---

## R5. 根树 refs 的语义与展示

这组更偏“观察/文档”，但实际使用中很容易误判。

### 5.1 一个 UUID 只有一个名字，`set-refs` 是移动/改名

观察：`tree init . --set-name root-lab` 后，`tree refs` 出现 `root-lab`。随后：

```sh
rola tree set-refs v1 b189ea01-3364-4605-9951-4ca2c15f5190
rola tree refs
```

`root-lab` 从列表中消失，变成 `v1`。随后 `track` v2，`v1` 的版本从 `9a24921…` 自动前进到 `d433485…`。

这符合“名称指向树 UUID，而不是版本”的模型，但帮助里“创建或移动一个本地引用”不够显式。建议文档明确：

- ref 是树身份的名字，不是版本标签；
- 同一个 UUID 只保留一个名字；
- `set-refs` 会移动/改名，而不是添加别名；
- 追踪新版本后，指向该 UUID 的 ref 会跟随到新版本。

### 5.2 子树里的 `tree refs` 显示工作区级引用

在 `fine/tree-toy` 里执行 `tree refs`，会列出工作区级的 `main`（一个旧 UUID `b08e4908…` / 版本 `44aa2fd…`），没有作用域提示，也没有“目标是否存在/是否当前”的状态。建议：

- 输出加“工作区根树引用”范围说明；
- 增加 `local / missing / current` 之类的列；
- 或在子树上下文隐藏该命令。

### 5.3 `info/tree/current` 的名字可能不在 `tree refs` 里

`root-lab` 仍在 `.rola/info/tree/current`，但 `set-refs v1` 改名后，`tree refs` 不再列出 `root-lab`。建议明确“current 是首次同步前的待用名，refs 是本地引用表”，或在 `refs` 输出中同时显示 current 名称。

### 5.4 按旧 UUID 回切失败，但按 ref 名成功

复现：

```sh
rola retrack . <旧版本>                 # 回到 v1
rola retrack . --fork --set-name old-v1 # 新 UUID 85fb5dcb… 停在 v1
rola retrack . b189ea01-…               # 原 UUID
```

**实际**

```text
Error: 本地与上游的布局都没有条目 `b189ea01-…`
Help: 请用 `rola fetch` 取回保险库的布局，或用 `--fork` 给文件换一个新的 Uuid
```

但 `rola retrack . v1` 是成功的。

**建议**

- `retrack` 也接受 ref 中记录的 UUID；或
- 错误提示中建议“使用引用名 `v1`”。

### 5.5 JSON 的 `refs[].current` 语义

`status . --json` 中，`v1` 指向当前版本时仍可能是 `"current": false`；它看起来表示“名字是否等于 `info/tree/current`”，而不是“版本是否为 head”。建议改名或文档说明。

### 5.6 根树分支 recipe（当前可用流程）

```sh
rola retrack . <旧版本哈希>
rola retrack . --fork --set-name <分支名>
rola retrack . <原引用名>        # 回到原树
rola retrack . <原版本哈希>      # 原树前进回新版本
```

`--fork` 不能同时给目标版本；必须先 `retrack` 到目标版本，再 fork。

---

## R6. `ls-tree` 的目录条目显示 `-`

**实际**

```text
040000 tree -	assets
040000 tree -	src
```

**建议**

显示子节点短哈希，例如 `040000 tree 7ea3de8 assets`，方便与底层 `RLTN` 节点对照和调试。

---

## R7. 树条目被描述成“文件无人持有”

`rola status fine/tree-toy` 对一个树条目输出：

```text
文件无人持有
```

建议按条目类型输出“树无人持有”或中性的“条目无人持有”。

---

## R8. `.rola/EDITING.md` 消息残片未清理

`.rola/EDITING.md` 中保留了类似：

```text
ok
# 将以 `catilgrass` 的身份追踪文件 `ok`，请留下消息
```

看起来是一次 `track` 成功后的编辑器缓冲。若这是临时文件，建议成功后清理；若有意保留，建议在文档中说明。

---

## UX1. `??????? *` 视觉状态缺少解释

在手工改过 Layout（`layout entry update`）或工作树基线未确认时，`status <path>` 会出现：

```text
??????? * (LOCAL:ok) ???: ???
```

内容实际上与版本存储一致；`track` 会空操作，`retrack` 会报“有从未记录的改动”，`align <path> --restore` 后消失。

这不是对象模型错误（属于视觉/工作树状态），但建议在该行补一个提示，例如：

```text
??????? * (LOCAL:ok) ???: ???   [工作树基线未确认；可尝试 align --restore]
```

---

## 已验证正常的行为

- `rola pack` 能干净归并：`storage/packed` 210 → 4 个文件，`storage/tree-index` 198 → 1，`index/packed` 4 → 2，散装 `obj/` 归零；工作区状态不变。体积不变（未启用 `--garbage-collect`）。
- 离线：`status` / `track` / `retrack` / `cut` / `collapse` / `fs-ops` / `tree` 全部可用；`hold` / `giveup` / `sync` / `fetch` 才需要保险库。
- 树节点格式：`RLTN` + 根节点 `flags=1` 带描述 key、`flags=0` 无描述；`RLBR` 基线记录保存 version + 根 key；`RLTA` 缓存条目。与 `vcs-knowledge/tree` 文档一致。
- `tree diff-stat` 可以直接吃版本哈希，输出 `M` / `A` 很清楚。
- `tree retrack` 能正确回退/恢复文件（包括删除新增文件）。
- `tree init .` 会要求 `--set-name`，并在清空根目录前给出不可逆确认；行为合理。

---

## 备注

- 根树实验在 `root-lab/` 副本里完成，未改动 `omg-ws` 原有 Layout；实验完成后副本已删除。
- 本 README 当前未 `track`，等待手动记录/同步。
