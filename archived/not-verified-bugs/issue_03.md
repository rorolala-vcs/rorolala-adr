---
id: R3
status: open
severity: medium
area: app/cli/rola/src/vcs_index/cmd_vcs_index_ls_versions.rs
verified-on: 17d3108e
date: 2026-12-07
---

# R3 vcs-index ls-versions 的 JSON 缺少 version 哈希

## 结论

仍存在。人类表格有“版本”列，`--json` 的每条记录只有 `version_num`、`version.variant` 和 `variant` 对象，没有 version 自身的哈希。脚本无法从 variant 映射回 version。

## 复现

在 `D:\rorolala-test\omg-ws` 运行：

```sh
rola vcs-index ls-versions --json-pretty
```

实际输出的一条记录：

```json
{
  "version_num": 1,
  "version": {
    "variant": "21e2d96792ab0732fe3169ff3d5a91ba0f49d94c47781a30109064d6da6daaaf"
  },
  "variant": {
    "storage_hash": "df6f3f6ee69db2fa40cc723ce5684fad7c2460b62c43ca906f0ca6bad8128ccc",
    "base_version": "ccba363c3f576d7fae74519f47a82d275e225dbd809d1d3a0b80f391a607a219",
    "join": null,
    "creator": "1b26135e0951d9b76b54e7f7cade7a34cbb2acf539582389d9089eab91e92ad6",
    "message": "c2e22749f49e0f493a191b88b9fb803d0f7a21d854b543cba347efa97f7ad2c7"
  }
}
```

人类输出同一记录有版本哈希：

```text
1  b3c6af6  21e2d96
```

## 根因

`app/cli/rola/src/vcs_index/cmd_vcs_index_ls_versions.rs:90-115` 在非结构化路径里构造了带 `"hash": key.hex()` 的 `published` 值，但 `--json` 走的是 `render_each!(&versions)`，序列化的是 `ItemVersion`。

`ItemVersion`（`app/cli/rola/src/vcs_index/cmd_vcs_index_ls_versions.rs:128-137`）只有 `version_num`、`version` 和 `variant`。`Version` 的序列化只有 `variant`，因为 `version_num` 标了 `#[serde(skip)]`，而 version 自身的哈希是索引键，不在 `Version` 结构里（`modules/vcs/src/version.rs:22-34`）。

## 影响

- 脚本只能解析人类表格或试错，无法从 JSON 稳定地拿到 version 哈希。
- `rola status --json` 已经有 `version_hashes`，两个列表命令的 JSON 形状不一致。
- 与 R1 叠加时，用户更难判断人类视图里的哈希对应哪个版本。

## 建议

给 `ItemVersion` 增加版本哈希字段，并在构造时用索引键 `key.hex()` 赋值。字段名需要接口负责人确认，现有非结构化路径已经使用 `"hash"`，可以沿用它：

```json
{
  "hash": "b3c6af63bcd41e0ebb49ae0a1d6b8df9b17c8b7c94d1d2fbade3fcc2519b313c",
  "version_num": 1,
  "version": { "variant": "..." },
  "variant": { "...": "..." }
}
```

人类渲染器可以直接用这个字段，或继续用 `item.version.hash().hex()`，两者应相等。不要只加在 `published` 里，因为 `--json` 不读它。

## 核实方式

- 在 `D:\rorolala-test\omg-ws` 运行只读命令 `vcs-index ls-versions --json-pretty` 和 `vcs-index ls-versions`。
- 阅读 `cmd_vcs_index_ls_versions.rs` 的 `handle`、`ItemVersion` 和 `Version` 的 serde 属性。
