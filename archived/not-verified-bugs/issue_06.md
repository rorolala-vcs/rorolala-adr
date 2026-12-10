---
id: R6
status: open
severity: low
area: app/cli/rola/src/tree/cmd_tree_ls_tree.rs, modules/tree/src/structure.rs
verified-on: 17d3108e
date: 2026-12-07
---

# R6 tree ls-tree 的目录条目显示 `-`

## 结论

仍存在，但这是当前 `TreeStructure` 模型的结果，不是回归。目录条目没有子节点 key，`ls-tree` 只能打印 `-`。

## 复现

```sh
rola tree ls-tree 44aa2fd
```

实际输出的开头：

```text
040000 tree -	.agents
040000 tree -	.agents/skills
040000 tree -	.agents/skills/changelog-entry
100644 blob 02e4c08	.agents/skills/changelog-entry/SKILL.md
040000 tree -	.cargo
100644 blob b16a4ef	.cargo/config.toml
```

`--json` 的 `storage` 字段同样是 `"-"`。人类输出与 JSON 在 `app/cli/rola/src/tree/cmd_tree_ls_tree.rs:240-305` 中硬编码。

## 根因

`TreeEntry` 的目录构造只保存 `path` 和 `kind`，没有子节点 key（`modules/tree/src/structure.rs:78-114`）。`TreeReader::structure` 在遍历节点时把节点展开成路径条目，丢掉每个目录自己的节点 key（`modules/tree/src/node.rs:514-533`）。

## 影响

- 用户不能像 Git 的 `ls-tree` 那样用目录哈希和底层 `RLTN` 节点对照。
- 调试树结构时需要另外读节点，`ls-tree` 的用途少了一半。

## 建议

先确认 `ls-tree` 要回答的问题：

- 如果要保持“结构投影”的语义，目录没有内容哈希，`-` 是准确的值。应在帮助中说明，而不是把它当 bug。
- 如果要提供 Git 风格的目录 OID，需要让 `TreeEntry` 携带目录的节点 key，或者新增一个按节点读取的列表模式。前者会影响 `TreeEntry` 的构造、序列化和所有使用方，后者对现有结构的影响更小。

`ls-tree` 的帮助目前只写“目录被回答为 `040000 tree -`”（`app/cli/rola/src/tree/cmd_tree_ls_tree.rs:64-70`），建议至少补充原因，避免用户把它当成漏掉的字段。

## 核实方式

- 在 `D:\rorolala-test\omg-ws` 运行只读命令 `tree ls-tree 44aa2fd`。
- 阅读 `cmd_tree_ls_tree.rs` 的 `rows` 和 `row_values`，以及 `TreeEntry`、`TreeReader::structure`。
