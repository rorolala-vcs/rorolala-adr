---
id: R4
status: fixed
severity: medium
area: app/cli/rola/src/cmd_status.rs, app/cli/rola/src/cmd_retrack.rs
verified-on: 17d3108e
date: 2026-12-07
---

# R4 核实：status 已改为打印版本哈希

## 结论

原问题在 HEAD 已修复，不能按报告步骤复现。`c2e688ac` 让 `rola status <路径>` 和 `rola vcs-index lookback` 默认用 version 哈希标行，并新增 `--show-variant-hash` 把 variant 哈希放在左侧；`status --json` 也提供 `version_hashes`。

`retrack` 仍然只接受 version 哈希，不接受 variant 哈希。这与命令当前文档一致：目标可以是步数 `~N`、版本号、version 哈希、`Uuid` 或保险库布局中的路径。报告里的矛盾来自旧版 `status` 打印 variant 哈希。

## 核实

在 `D:\rorolala-test\omg-ws` 运行：

```sh
rola status fine/ok
rola status fine/ok --show-variant-hash
rola status fine/ok --json-pretty
```

默认输出的第一列是 version 哈希，`--show-variant-hash` 输出两列：

```text
29f96a3 b3c6af6 o (LOCAL:ok) catilgrass: visual demo version
21e2d96 ccba363 o catilgrass: 离线玩耍第二版
5b1afd5 ccba363 o catilgrass: ok
```

`--json-pretty` 里的 `version_hashes`：

```json
{
  "2": "13a23544c2c8fd071486b8be9fb76237e6b4ac5585ec3f39b9871295967cb4bc",
  "1": "b3c6af63bcd41e0ebb49ae0a1d6b8df9b17c8b7c94d1d2fbade3fcc2519b313c",
  "0": "ccba363c3f576d7fae74519f47a82d275e225dbd809d1d3a0b80f391a607a219"
}
```

`retrack` 的目标解析在 `src/write/retrack.rs::recording_of`（`src/write/retrack.rs:3140-3203`）只把哈希交给 `resolve_hash` 在版本集合里查找；variant 哈希会得到 `TargetRefusal::NotAVersion`，错误文案是 `retrack.err_not_a_version`（`app/cli/rola/i18n/cmd_retrack.yml:224-230`）。

## 剩余问题

- R1 还在：`status` 打印的 version 哈希本身错位。复制最上面一行的哈希去 `retrack` 会回到上一版。这个问题应单独按 issue_01 修复。
- 如果接口负责人希望 `retrack` 接受 variant 哈希，需要先确认接口，再让 `recording_of` 把 variant 解析到它产生的 version，或者把 variant 所属的 version 找出来。当前行为没有违反文档，不应直接改。

## 建议

关闭 R4 的原问题。保留一个低优先级的 UX 建议：当输入的哈希在本索引里是 variant 而不是 version 时，错误信息可以指出“这是 variant，它属于版本 X”，而不是只说“不是版本”。是否接受 variant 作为目标，属于接口决定，先问接口负责人。

## 核实方式

- 阅读 `c2e688ac` 的改动和当前 `status` 的选项。
- 在 `D:\rorolala-test\omg-ws` 运行上述只读命令。
- 阅读 `recording_of` 和 `resolve_target` 的目标解析路径。没有运行 `retrack`，因为它会写入 Layout 或文件。
