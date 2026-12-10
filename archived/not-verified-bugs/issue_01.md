---
id: R1
status: open
severity: medium
area: app/cli/rola/src/graph.rs, modules/vcs/src/lookback.rs
verified-on: 17d3108e
date: 2026-12-07
---

# R1 版本链每行显示的是基础版本的哈希

## 结论

仍存在。`rola status <路径>` 和 `rola vcs-index lookback` 的人类视图把每个版本行标成它基于的版本（下一行）的哈希，最上面一行因此显示上一版的哈希；线性链的最旧两行还会显示同一个哈希。`--json` 的 `version_hashes` 是正确的。

## 复现

在 `D:\rorolala-test\omg-ws` 上，`main` 是一棵树：

```sh
rola status main
```

实际输出：

```text
ac45937 o (main) (REF:main) catilgrass: fine
db81189 o catilgrass: NEXT
51cfb41 o catilgrass: A
c943b04 o catilgrass: track
f0c64a8 o catilgrass: First Init
3ecc20e o catilgrass: OK
3ecc20e o catilgrass: First
```

同一对象 `rola status main --json-pretty` 的 `version_hashes`：

```text
6 -> 44aa2fd
5 -> ac45937
4 -> db81189
3 -> 51cfb41
2 -> c943b04
1 -> f0c64a8
0 -> 3ecc20e
```

版本 6 的行显示版本 5 的哈希，版本 5 的行显示版本 4 的哈希，依次下移。版本 1 和版本 0 都显示版本 0 的哈希。报告里的两版本树也是这个规律：两行都显示版本 0 的哈希。

## 根因

`modules/vcs/src/lookback.rs` 里的 `LevelView.number` 是这一层变体所基于的版本号，不是它产生的版本号。`gather` 构建 spine 时用 `level = top - 1 - at`（`modules/vcs/src/lookback.rs:381`），`modules/status/src/graph.rs::versions_of` 也用 `level.number + 1` 来找该层产生的版本（`modules/status/src/graph.rs:229-234`）。

`app/cli/rola/src/graph.rs::rows` 把 `level.number` 直接当作产生的版本号：

- `app/cli/rola/src/graph.rs:177-201` 用 `version_hashes.get(&level.number)` 给该层的合并变体和 spine 变体取版本哈希。
- `app/cli/rola/src/graph.rs:207-214` 给 `first` 取 `version_hashes[0]`，这一步是正确的。
- `app/cli/rola/src/graph.rs:196` 的 `produced.insert(number + 1, ...)` 也说明这一层产生的版本号是 `number + 1`。

同时 `LevelView.number` 的文档写的是 “The number of the version this level stands for”（`modules/vcs/src/lookback.rs:56`），与 `Node.level` 的 “the number of the version it is based on”（`modules/vcs/src/graph.rs:75`）不一致。

## 影响

- 用户从 `status` 复制最上面一行的哈希去 `retrack`，会回到上一版，而不是当前版。
- 树的线性历史只有两版时，两行显示同一个哈希，无法区分。
- `vcs-index lookback` 与 `status` 使用同一份绘制代码，问题相同。
- `--json` 的 `version_hashes` 与 Desktop 的 `VersionGraph` 版本列表是正确的，只有终端绘制错位。

## 建议

先确定 `LevelView.number` 的含义，再让所有读取方一致。按当前代码和 `Node.level` 的语义，保留“基础版本号”的含义更稳：

- spine 行用 `version_hashes[level.number + 1]`；`first` 行仍用 `version_hashes[0]`。
- 合并进来的变体没有在本链中产生版本，可以继续用 `version_hashes[level.number]` 表示它基于的版本，或者改为显示变体哈希。这个选择需要接口负责人确认。
- 把 `LevelView.number` 的文档改成“这一层变体所基于的版本号”，或者改名为 `base`。
- 测试辅助 `chain()` 目前把 `level.number` 直接映射成版本哈希（`app/cli/rola/src/graph.rs:1130-1135`），它把错误固化进了期望值。应改成按 `number + 1` 映射 spine 版本，并增加一个从真实 `Lookback` 读取的测试，断言最上面一行等于 `version_hashes[top]`。

## 核实方式

- 阅读上述代码路径，确认 `level.number` 的赋值和 `version_hashes` 的键。
- 在 `D:\rorolala-test\omg-ws` 运行只读命令 `status main` 和 `status main --json-pretty`，输出如上。
- 没有修改工作区，没有运行 `track`、`retrack`、`cut`。
