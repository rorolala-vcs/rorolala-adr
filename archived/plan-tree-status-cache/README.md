---
base-commit: d7c1724
date: 2026-12-06
work-on: wip/root-tree
---

# 让 `rola tree status` 的本地缓存真正降低读盘开销

## Goal

完成后，未变化的树上第二次 `rola tree status` 不再读取任何文件内容，不再从 storage 重读已记录的树节点，也不重写未变化的摘要缓存。文件的变更时间或身份变化时摘要会失效，缓存缺失、损坏或版本不符时仍回退到 storage。`rola status` 中调用 `Tree::status` 的树读取也获得同样收益。没有新增命令、旗标或用户可见文案。

## Decisions

| Decision     | Value                                                                  | Why                                                                                                                                                                                                                                        |
| ------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 摘要缓存格式 | `Cache::VERSION` 升到 `3`，`Entry` 保存 `Stamp`                        | 旧缓存按空缓存处理，下一次运行重建；不写迁移代码                                                                                                                                                                                           |
| 文件戳       | `Stamp` 保存 mtime、size、change、identity                             | Unix 用 `ctime`、`dev`、`ino`；Windows 用 `GetFileInformationByHandleEx(FileBasicInfo)` 读 `ChangeTime`，用 `GetFileInformationByHandle` 读 volume serial 和 file index，依赖锁文件已有的 `windows-sys 0.61.2`；其他平台只有 mtime 和 size |
| racy clean   | 文件 mtime 不早于缓存文件 mtime 时重新读取                             | 覆盖同一时间戳刻度内的写入；缓存文件 mtime 只在内存中读取，不编码                                                                                                                                                                          |
| 结构缓存     | baseline 的 `record` 保存 `TreeNodes::encode()` 的结构字节             | 命中时不打开 storage；缺失或解码失败时回退 `read_structure`                                                                                                                                                                                |
| 旧文件兼容   | `record` 不存在时，`root` 和 `version` 仍读旧的 `tree`、`version` 文件 | 升级后的第一次 `rola status` 不会把旧树当成没有 baseline；下一次写入生成 `record` 并删除旧文件                                                                                                                                             |
| 写回         | `Tree::status` 只在摘要条目变化时写 `entries`                          | `Cache` 的相等比较忽略缓存文件 mtime；避免每次 status 重写整个缓存                                                                                                                                                                         |
| 接口         | 不新增命令、旗标或 i18n 键                                             | 缓存是内部实现，用户不需要选择                                                                                                                                                                                                             |
| 分支         | `wip/root-tree`                                                        | 用户选择在现有 root-tree 分支上执行                                                                                                                                                                                                        |
| 基线         | `d7c1724`                                                              | 用户决定在 `wip/root-tree` 上执行；缓存相关文件与 `main` 的 `610c3d8` 相同，changelog 已有 root-tree 条目，S6 在其后追加                                                                                                                   |

## Steps

### S1 增加跨平台文件戳并升级摘要缓存格式

- **Files**：`Cargo.toml`、`Cargo.lock`、`tests/Cargo.lock`、`modules/workspace-analyze/Cargo.toml`、`modules/workspace-analyze/src/stamp.rs`（新建）、`modules/workspace-analyze/src/lib.rs:1`、`modules/workspace-analyze/src/cache.rs:38`、`modules/workspace-analyze/src/scan.rs:23`、`modules/workspace-analyze/src/tree_diff.rs:519`
- **Change**：现在 `cache::Entry` 只保存 `seconds`、`nanos`、`size`，`scan::Found` 也只带这三个字段，`read_entry` 和 `entry_of` 用它们构造 `Entry`。改为：
  - 新建 `stamp` 模块，定义 `Time`、`Identity`、`Stamp`，以及 `Stamp::of(&Path, &fs::Metadata)`，并在 `lib.rs` 导出。Unix 实现读 `MetadataExt` 的 `ctime`、`ctime_nsec`、`dev`、`ino`；Windows 实现打开文件后调用 `GetFileInformationByHandleEx(FileBasicInfo)` 读 `ChangeTime`，调用 `GetFileInformationByHandle` 读 volume serial 和 file index；其他平台只填 mtime 和 size，`change`、`identity` 为 `None`。
  - `scan::Found` 用 `stamp: Stamp` 取代 `size: u64`、`seconds: u64`、`nanos: u32`，`scan::stamp` 返回 `Stamp`。
  - `Entry` 保存 `stamp: Stamp`。保留 `Entry::new(seconds, nanos, size, digest, spans)` 作为不带 change 和 identity 的构造器，新增 `Entry::from_stamp(stamp, digest, spans)` 供扫描使用。`same_stamp(&Stamp)` 比较全部字段。保留 `Entry::size()` 访问器，返回 `stamp.size`。
  - `Cache::VERSION` 从 `2` 升到 `3`，编码和解码 `stamp` 的各个字段；旧版本按空缓存处理。
  - 更新 `tree_diff::read_entry`、`tree_diff::entry_of` 和 `cache.rs` 的测试构造。
- **Verify**: `cargo test -p rorolala-workspace-analyze --all-features`
- **Status**: done 2026-12-06

### S2 在摘要复用前加 racy-clean 判断

- **Files**: `modules/workspace-analyze/src/cache.rs:151`, `modules/tree/src/scan.rs:187`
- **Change**：现在 `scan::read_file` 只看 `Entry::same_stamp` 就复用摘要。改为：
  - `Cache` 增加只在内存中的 `written: Option<Time>`。`Cache::read` 在读取字节前取缓存文件的 mtime，填入 `written`；`Cache::write` 不编码这个字段。
  - 新增 `Cache::reusable(&self, path: &LayoutPath, stamp: &Stamp) -> bool`：条目存在、`same_stamp` 成立，并且 `stamp.modified` 严格早于 `written`。`written` 为 `None` 时视为 racy，重新读取。
  - `scan::read_file` 改用 `previous.reusable(...)`。
  - 保留 `fingerprint::read` 的并行和 mmap 行为不变。
- **Verify**: `cargo test -p rorolala-workspace-analyze --all-features`
- **Status**: done 2026-12-06

### S3 把已记录的树结构缓存进 baseline

- **Files**: `modules/tree/src/baseline.rs:16`, `modules/tree/src/consts.rs:21`, `modules/tree/src/tree.rs:171`, `app/cli/rola-migrate/src/tools/tree_bumper.rs:329`
- **Change**：现在 baseline 只保存 `tree`（根节点 key）和 `version`，`Baseline::structure` 用根 key 从 storage 重读全部节点。改为：
  - 在 `.rola-tree/base/` 新增 `record` 文件，并在 `modules/tree/src/consts.rs` 增加 `BASELINE_RECORD`。格式为固定的头部加结构字节：magic `RLBR`、format version `1`、Layout version `[u8; 32]`、root key `[u8; 32]`、structure length `u64`、头部 CRC32、`TreeNodes::encode()` 的结构字节、结构 CRC32。`root` 和 `version` 只读头部并校验头部 CRC，不读结构字节。
  - `Baseline::write_structure` 编码 `TreeNodes`，用临时文件加 rename 写 `record`，成功后再删除旧的 `tree` 和 `version`，删除失败忽略。
  - `Baseline::structure` 先读 `record`，校验结构 CRC 后 `TreeNodes::decode` 并返回 `structure()`，不打开 storage。`record` 不存在、没有结构字节、校验失败或解码失败时，回退到 `TreeReader` 通过 `root` 和 storage 读取；仍然失败才返回 `None` 或错误。
  - `Baseline::root` 和 `Baseline::version` 先读 `record` 头部；`record` 不存在时读旧的 `tree` 和 `version` 文件，保证升级后的第一次读取仍有 baseline。
  - `Tree::recorded_of`：`fresh_for` 为真时走 `baseline.structure(store)`；`record` 缺失、结构缺失或版本不符时走 `read_structure(index, store, &version)`，成功后调用 `baseline.write_structure` 写回，写失败忽略。
  - `Baseline::write`（`tree_bumper` 使用）保留已有结构字节，用新的 root 和 version 写 `record`；解码后的结构根 key 与新的 root 不一致，或没有结构字节时，写空结构。
  - 更新 `modules/tree/src/tree.rs:160-164` 的注释：`record` 命中时不打开 storage，缺失时从 storage 读取并写回。
- **Verify**：`cargo test -p rorolala-tree --all-features` 和 `cargo test -p rola-migrate --all-features`
- **Status**: done 2026-12-06

### S4 只在摘要变化时写回 entries

- **Files**: `modules/workspace-analyze/src/cache.rs:151`, `modules/tree/src/scan.rs:16`, `modules/tree/src/tree.rs:332`
- **Change**：现在 `Tree::status` 每次都用 `scanned.cache` 覆盖 `entries`。改为：
  - `Entry` 已经实现 `PartialEq` 和 `Eq`；为 `Cache` 增加 `same_entries(&self, other: &Cache) -> bool`，只比较 `entries`，不比较 `written`。不要为 `Cache` 派生 `PartialEq`，避免 `written` 让每次比较都不等。
  - `Scanned` 增加 `cache_changed: bool`；`scan` 在返回前用 `!cache.same_entries(previous)` 填充。
  - `Tree::status` 只在 `scanned.cache_changed` 为真时调用 `write_entries`。
  - `align`、`track`、`retrack`、`tree` 等写入路径保持现状，仍可无条件写；它们可以在后续单独采用这个标志。
- **Verify**: `cargo test -p rorolala-tree --all-features`
- **Status**: done 2026-12-06

### S5 补缓存行为测试

- **Files**: `modules/tree/src/baseline.rs:162`, `modules/workspace-analyze/src/cache.rs:426`
- **Change**：增加以下测试：
  - `a_record_answers_without_the_store`：写入结构后，用一个没有节点的 `StorageSet` 调用 `Baseline::structure`，仍能返回结构。空 store 的 `read_tree` 会失败，测试通过就证明没有读取节点。
  - `a_corrupt_record_is_no_record`：分别翻转头部和结构字节各一个字节。头部损坏时 `version` 和 `root` 不再给出旧值；结构字节损坏时 `structure` 返回 `None`；两种情况都让调用方回退到 storage。
  - `an_old_baseline_is_still_read`：只写旧的 `tree` 和 `version` 文件，`root`、`version` 仍能读到；把根节点写入 store 后，`structure` 走 storage 回退并返回结构。
  - `an_older_file_reuses_its_digest`：`Cache::reusable` 在文件 mtime 严格早于缓存 mtime 时为真，相等或更晚时为假，`written` 为 `None` 时为假。
  - `an_unchanged_cache_compares_equal`：`same_entries` 在条目相同、`written` 不同时返回真。
- **Verify**：`cargo test -p rorolala-tree --all-features` 和 `cargo test -p rorolala-workspace-analyze --all-features`
- **Status**: done 2026-12-06

### S6 更新 README 和 changelog

- **Files**: `modules/tree/README.md:5`, `modules/workspace-analyze/README.md:5`, `dev/CHANGELOG-DETAILS.md`
- **Change**：在 `modules/tree/README.md` 的 Boundary 中把 baseline 的描述从只保存版本和根 key 改为同时保存结构缓存。在 `modules/workspace-analyze/README.md` 的 Introduction 中点明缓存按 mtime、size、change 和 identity 失效。按 `changelog-entry` 技能用 `cargo changelog` 增加一条记录，写明 `rola tree status` 命中 baseline 结构时不再打开 storage，摘要缓存只在条目变化时写回，升级后的第一次运行会重建一次缓存。
- **Verify**：`cargo ci doc`，以及对两个 README 和 changelog 新增段落运行 `python .agents/skills/write-documents/scripts/check_symbols.py`。
- **Status**: done 2026-12-06

## Verification

按顺序运行本次改动触及的 gate 步骤：

- `cargo ci fmt`
- `cargo ci fmt-check`
- `cargo ci test`
- `cargo ci clippy`
- `cargo ci doc`
- `cargo ci integration-test`
- 提交前运行 `cargo ci check`，以它的退出码为准。

不运行 `i18n`、`generated`、`dotnet-lint`、`dotnet-check`：这次没有运行时文案、没有 FFI 或生成文件、没有 C# 改动。没有新增计时基准，`a_record_answers_without_the_store` 用空 storage 证明节点读取被跳过。

## Out of scope

- `Layout::open` 每次读取 16 个 shard 的固定开销（审计 AD-005）。跨进程 Layout 缓存是另一项改动。
- 缓存损坏时的诊断输出（审计 AD-004）。这次保持静默重建。
- `rola status` 的 workspace 级状态缓存、桌面端 `rola_tree_status`、storage 的 pack 布局。
- 新增 `tree cache clear`、`--no-cache` 等命令或旗标。
- 在 Windows 上同时恢复 mtime 和 `ChangeTime` 的工具。这需要同时改两个时间戳，超出缓存的失效范围。
- 计时基准或 `criterion` 设置。

## Revisions

| Date       | Base    | What changed                                                                                                                                                                       |
| ---------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-06 | 610c3d8 | 第一版。审计读于 `d7c1724`，缓存相关文件在 `main` 上相同；本计划不改 `cmd_tree_status.rs`。                                                                                        |
| 2026-12-06 | d7c1724 | 按用户决定改在 `wip/root-tree` 上执行。`modules/tree`、`modules/workspace-analyze`、`app/cli/rola-migrate` 无漂移；`dev/CHANGELOG-DETAILS.md` 已有 root-tree 条目，S6 追加新条目。 |
| 2026-12-06 | d7c1724 | 用户批准新增 `windows-sys 0.61.2`。Windows 用 `ChangeTime` 加文件身份，不使用 `std` 的不稳定 `windows_by_handle` API。`Cargo.lock` 和 `tests/Cargo.lock` 随依赖更新。              |

## Open questions
