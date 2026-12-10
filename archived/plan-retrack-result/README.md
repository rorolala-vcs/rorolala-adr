---
base-commit: 17d3108
date: 2026-12-07
work-on: wip/retrack-result
---

# retrack 结果消息：按移动方向说前进和后退

## Goal

`rola retrack` 移动版本指针后，提示按实际方向说“前进”或“后退”，不再一律说“已回退至”。同一条链上移动时，消息给出目标哈希、所在版本 `#N` 和移动了几个版本；目标是另一条链时，只说目标哈希和所在版本。旧版本号和是否同链进入 `--json`、C ABI 和 C# 绑定，方向由命令按两个版本号算出。

## Decisions

| Decision     | Value                                                                      | Why                                                                                 |
| ------------ | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 方向词       | 前进 / 后退                                                                | retrack 是移动版本指针，不是与上游比较；用户确认                                    |
| 距离         | 同链且旧版本号已知时给出；跳链不给                                         | 另一条链的版本号与旧链的版本号相减没有意义                                          |
| 版本号       | `#N`                                                                       | 用户选择；retrack 的其余结果消息也统一成 `#N (hash)`                                |
| 目标哈希     | 7 位头                                                                     | 沿用 `named()` 现有的长度                                                           |
| 未知版本号   | 只说哈希                                                                   | `number` 为 `None` 时没有 `#N` 可说                                                 |
| 仅索引       | `，仅索引`                                                                 | 避免“（前进 1 个版本）（仅索引）”两个括号叠在一起                                   |
| 库字段       | `previous_number: Option<u64>` 和 `on_chain: bool`                         | 命令要判断方向和距离，库是唯一同时持有旧链和目标版本的地方                          |
| 旧版本号来源 | 当前链长度减一                                                             | `Version::version_num` 是派生值，从索引读回来的版本带 `UNKNOWN_VERSION`，不能直接用 |
| 同链判断     | 目标在当前链上，或目标的链能追溯到当前版本                                 | 前进目标不在当前链上，只查祖先链会把它误判成跳链                                    |
| C ABI        | `WriteRetrack` 加 `previous_number_present`、`previous_number`、`on_chain` | 用户要求 C ABI 和 C# 绑定同步                                                       |
| 范围         | 只改 `retrack` 的结果和字段；`tweak` 的 `V{N}` 不动                        | 控制面积                                                                            |

官方仓库没有覆盖这次措辞问题的 issue。`#10` 是关于 `sync --force-up` 的，不涉及 retrack。

当前工作树有两处未提交改动：`app/cli/rola/src/cmd_track.rs` 和 `app/cli/rola/i18n/cmd_track.yml`。本计划不碰这两个文件。

## Steps

### S1. 库记录旧版本号和是否同链

- **Files**: `src/write/retrack.rs:1139`（`RetrackedPath`）、`src/write/retrack.rs:1505`（`record_version`）、`src/write/retrack.rs:2119`（`resolve_target`）、`src/write/retrack.rs:1620` 和 `src/write/retrack.rs:1776`（两处构造）、`src/write/retrack.rs:2492`（`retrack_tree`）、`src/write/retrack.rs:3731` 和 `src/write/retrack.rs:4616`（测试）
- **Change**:
  - `RetrackedPath` 在 `number` 之后加：
    ```rust
    /// The number of the version the path recorded before the move, when it is known.
    pub previous_number: Option<u64>,
    /// Whether the version moved to is on the same chain as the one the path recorded.
    pub on_chain: bool,
    ```
  - `resolve_target` 的返回类型从 `Result<(Blake3Hash, Option<u64>), RetrackRefusal>` 改成 `Result<(Blake3Hash, Option<u64>, bool), RetrackRefusal>`，第三个值是 `on_chain`：
    - `VersionTarget::Steps`、`VersionTarget::Number`、以及落在 `chain` 上的 `VersionTarget::Hash` 返回 `true`。
    - 落在 `chain` 外的 `VersionTarget::Hash` 先读目标版本，再读目标的祖先链；目标链里出现当前版本（`chain[0]`）时返回 `true`，否则 `false`。目标链读不出来时也返回 `false`，让这次 retrack 继续，只是消息不带方向。
  - `record_version` 接住第三个值：
    ```rust
    let (target, number, on_chain) = resolve_target(run, &chain, &asked)?;
    let previous_number = u64::try_from(chain.len() - 1).ok();
    ```
    `chain[0]` 是当前版本，`chain` 只读到根之前，所以当前版本的号就是 `chain.len() - 1`。把这个值和 `on_chain` 写进 `src/write/retrack.rs:1620` 的 `RetrackedPath`。
  - `switch_uuid` 的 `RetrackedPath`（`src/write/retrack.rs:1776`）记录的是另一个条目，不是沿本链移动，所以写 `previous_number: None, on_chain: false`。
  - `retrack_tree`（`src/write/retrack.rs:2492`）只关心目标哈希，把 `resolve_target` 的另外两个值丢给 `_`。
  - 测试构造补上新字段：`src/write/retrack.rs:3731` 用 `previous_number: Some(2), on_chain: true`，`src/write/retrack.rs:4616` 用 `previous_number: None, on_chain: false`。
- **Verify**: `cargo test -p librorolala retrack`
- **Status**: done 2026-12-07

### S2. C ABI 和 C# 绑定同步

- **Files**: `src/write/retrack.rs:807`（`retrack_at` 的 `# FFI` 文档）、`src/write/retrack.rs:838`（`WriteRetrack`）、`src/write/retrack.rs:863`（`of`）、`src/write/retrack.rs:900`（访问器）、`tests/ffi-c/ffi-write-flows/test.c:185`、`modules/rola-sharp/Write/WorkflowResults.cs:30`、`modules/rola-sharp/Write/WorkflowResults.cs:228`、`tests/rola-sharp/WriteTests.cs:1270`
- **Change**:
  - `WriteRetrack` 在 `number` 之后加：
    ```rust
    /// Whether the version the path recorded before the move has a number.
    previous_number_present: bool,
    /// That version's number, or 0 when it is not known.
    previous_number: u64,
    /// Whether the version moved to is on the same chain as the one the path recorded.
    on_chain: bool,
    ```
  - `WriteRetrack::of` 的 path 分支从 `path.previous_number` 和 `path.on_chain` 填这三个字段；tree 分支继续用 `..Self::default()`。
  - 加三个访问器，和 `number_present`、`number` 的写法一致：
    ```rust
    /// Whether the version the path recorded before the move has a number.
    #[must_use]
    pub const fn previous_number_present(&self) -> bool {
        self.previous_number_present
    }

    /// That version's number, or 0 when it is not known.
    #[must_use]
    pub const fn previous_number(&self) -> u64 {
        self.previous_number
    }

    /// Whether the version moved to is on the same chain as the one the path recorded.
    #[must_use]
    pub const fn on_chain(&self) -> bool {
        self.on_chain
    }
    ```
  - `retrack_at` 和 `WriteRetrack` 的 `# FFI` 文档补上三个字段：旧版本号是否有值、旧版本号、目标是否与旧版本同链；tree 的这三个字段没有意义。
  - C 测试在 `rola_write_retrack_changed` 之后加：
    ```c
    want(rola_write_retrack_previous_number_present(answer), "the version before the move has a number");
    want(rola_write_retrack_previous_number(answer) == 1, "the version before the move is the second one");
    want(rola_write_retrack_on_chain(answer), "the version moved to is on the same chain");
    want(rola_write_retrack_number(answer) == 0, "the version moved to is the first one");
    ```
  - C# 的 `RetrackResult` 记录在 `Number` 之后加 `int? PreviousNumber` 和 `bool OnChain`；`Retracks.Read` 的 path 分支读 `PreviousNumber(answer)` 和 `rola_write_retrack_on_chain(answer)`，tree 分支写 `null, false`，并加 `PreviousNumber` 辅助函数。
  - C# 的 `A_retrack_moves_a_file_one_version_back` 用 `WorkspaceWriter.Retrack`：后退断言 `Number == 0`、`PreviousNumber == 1`、`OnChain`；再用 `Record = second.Version` 前进，断言 `Number == 1`、`PreviousNumber == 0`、`OnChain`。`VaultWriter.RetrackFile` 返回 `WriteRestore`，没有这三个字段，不在本轮。
  - `src/write/retrack.rs:3731` 的测试里断言 `previous_number_present()`、`previous_number() == 2` 和 `on_chain()`；同一测试里的 tree 三项断言为假和 0。`src/write/retrack.rs:4616` 的测试断言三项为假和 0。
- **Verify**: `cargo dev export-lib`; `cargo ci integration-test`; `cargo ci dotnet-check`
- **Status**: done 2026-12-07

### S3. 命令按方向拼消息

- **Files**: `app/cli/rola/src/cmd_retrack.rs:644`（`moved_state`）、`app/cli/rola/src/cmd_retrack.rs:752`（`named`）、`app/cli/rola/src/cmd_retrack.rs:760`（`ResultRetrack`）、`app/cli/rola/src/cmd_retrack.rs:780`（`render_result_retrack`）、`app/cli/rola/i18n/cmd_retrack.yml:44`
- **Change**:
  - `ResultRetrack` 加 `previous_number: Option<u64>` 和 `on_chain: bool`，两个字段都要 `///` 文档；`moved_state` 从 `moved` 复制这两个值。
  - 把 `named()` 拆成两半：
    ```rust
    /// The head of a version's hash, as a person reads it.
    fn head(version: &str) -> &str {
        &version[..version.len().min(7)]
    }

    /// Names a version for a person: its number when it is known, and the head of its hash.
    fn named(version: &str, number: Option<u64>) -> String {
        let short = head(version);

        number.map_or_else(|| short.to_owned(), |number| format!("#{number} ({short})"))
    }
    ```
    `result_unchanged` 和 `result_uuid_*` 的消息不改 key，但 `%{version}` 从 `V1 (hash)` 变成 `#1 (hash)`。
  - 加一个纯函数和它的单元测试：
    ```rust
    /// How far the pointer moved, and which way: `true` is forward, `false` is back.
    fn travelled(
        number: Option<u64>,
        previous_number: Option<u64>,
        on_chain: bool,
    ) -> Option<(bool, u64)> {
        let (target, previous) = (number?, previous_number?);
        if !on_chain || target == previous {
            return None;
        }

        if target > previous {
            Some((true, target - previous))
        } else {
            Some((false, previous - target))
        }
    }
    ```
    测试覆盖：前进 2、后退 2、同号、跳链、旧号未知、目标号未知都返回正确结果。
  - `render_result_retrack` 先算 `hash` 和 `direction`：
    - `hash = head(&result.version)`。
    - `direction` 按 `travelled` 的结果选 `retrack.result_forward_one`、`retrack.result_forward`、`retrack.result_back_one`、`retrack.result_back`；没有方向时是空字符串。
    - `(true, true)` 分支在 `number` 有值时用 `retrack.result_retracked`，无值时用 `retrack.result_retracked_no_number`。
    - `(true, false)` 分支在 `number` 有值时用 `retrack.result_retracked_index`，无值时用 `retrack.result_retracked_index_no_number`。
    - 两个分支都用 `&result.path` 和 `hash` 作为 `t!` 的借用，避免 `number` 的两个闭包同时移动 `String`。
    - `(false, false)` 和 `(false, true)` 分支继续用 `named()`。
    - `(Some(from), Some(to))` 的三个分支继续用 `named()`。
  - `cmd_retrack.yml` 的键改成：
    ```yaml
    result_retracked:
      en: "path %{path} retracked to %{hash}, at version #%{number}%{direction}"
      zh-CN: "路径 %{path} 重追踪到 %{hash}，所在版本 #%{number}%{direction}"

    result_retracked_index:
      en: "path %{path} retracked to %{hash}, at version #%{number}%{direction}, index only"
      zh-CN: "路径 %{path} 重追踪到 %{hash}，所在版本 #%{number}%{direction}，仅索引"

    result_retracked_no_number:
      en: "path %{path} retracked to %{hash}"
      zh-CN: "路径 %{path} 重追踪到 %{hash}"

    result_retracked_index_no_number:
      en: "path %{path} retracked to %{hash}, index only"
      zh-CN: "路径 %{path} 重追踪到 %{hash}，仅索引"

    result_forward_one:
      en: " (1 version forward)"
      zh-CN: "（前进 1 个版本）"

    result_forward:
      en: " (%{distance} versions forward)"
      zh-CN: "（前进 %{distance} 个版本）"

    result_back_one:
      en: " (1 version back)"
      zh-CN: "（后退 1 个版本）"

    result_back:
      en: " (%{distance} versions back)"
      zh-CN: "（后退 %{distance} 个版本）"
    ```
- **Verify**: `cargo check -p rola`; `cargo test -p rola`; `cargo ci i18n`
- **Status**: done 2026-12-07

### S4. CLI 集成测试

- **Files**: `tests/cli/src/main.rs:4342`、`tests/cli/src/main.rs:4351`、`tests/cli/src/main.rs:4355`
- **Change**:
  - 在 4342 的 `retrack a.txt` 之后加：
    ```rust
    checked.stdout_has("the back message says it moved back", &ran, "1 version back");
    ```
  - 把 4351 的 `retrack a.txt top` 改成 `--lang zh-CN`，并加：
    ```rust
    checked.wants(
        "the forward message says 重追踪到",
        ran.stdout.contains("重追踪到"),
        &said(&ran),
    );
    checked.wants(
        "the forward message names the version and the distance",
        ran.stdout.contains("所在版本 #1") && ran.stdout.contains("前进 1 个版本"),
        &said(&ran),
    );
    checked.wants(
        "the forward message no longer says 已回退至",
        !ran.stdout.contains("已回退至"),
        &said(&ran),
    );
    ```
  - 在 4355 的 `--json retrack --fork` 检查里加：
    ```rust
    && value.get("previous_number") == Some(&JsonValue::Null)
    && value.get("on_chain") == Some(&JsonValue::Bool(false))
    ```
    这条确认新字段进入了 `--json`，fork 没有沿链移动，所以是空值和假。
- **Verify**: `cargo ci integration-test`
- **Status**: done 2026-12-07

### S5. 写 changelog，导出 lib 和 CLI，清理工作树

- **Files**: `dev/CHANGELOG-DETAILS.md`（由 `cargo changelog` 写）、`build/lib`（由 `cargo dev export-lib` 写）、`build/bin`（由 `cargo dev export-cli` 写）
- **Change**:
  - 加载 `changelog-entry` skill，用 `cargo changelog` 加一条 `feat(retrack): say which way a version moved`。
  - 跑 `cargo dev export-lib`，让 C 头文件、C++ 层、C# 绑定和 NuGet 包带上新字段。
  - 跑 `cargo dev export-cli`，让 `rola` 可以立刻手动验证。
  - 跑 `python dev/clean-up/clean-up-worktree.py`。
- **Verify**: 两个 export 退出码为 0；`git --no-pager status --short` 只剩计划内的源文件
- **Status**: done 2026-12-07

## Verification

按顺序跑这次改动会碰到的 `cargo ci` 步骤：

1. `cargo ci fmt`，再 `cargo ci fmt-check`。
2. `cargo ci i18n`：`cmd_retrack.yml` 的键和调用点都要对上。
3. `cargo ci test`：`librorolala` 的 retrack 测试，`rola` 的 `travelled` 单元测试。
4. `cargo ci clippy`：新字段和新访问器要过 `pedantic` 和 `nursery`。
5. `cargo ci doc`：`RetrackedPath`、`WriteRetrack` 和新访问器是公开项，`missing_docs` 会检查。
6. `cargo dev export-lib`，再 `cargo ci cpp-header`：C ABI 改了，C++ 伞头文件要针对新的头文件编译。
7. `cargo ci integration-test`：`tests/cli` 的新消息检查、`tests/ffi-c` 的新字段检查、`tests/rola-sharp` 的新属性检查。
8. `cargo ci dotnet-lint` 和 `cargo ci dotnet-check`：生成的 C# 绑定和测试改了。

不跑的理由：

- `generated`：这次没有改写入仓库的生成文件，`app/daemon-*/src/preferences.generated.h` 和 `src/exit_codes/explain.rs` 都不变。

完整 `cargo ci check` 由用户在提交前决定是否跑，20 到 30 分钟。

## Out of scope

- `result_unchanged` 和 `result_uuid_*` 的方向说明。它们只跟着 `named()` 把版本写法从 `V{N} (hash)` 改成 `#N (hash)`，不判断前进后退。
- `rola tweak` 的 `V%{number}` 写法，以及 `cmd_tweak.yml` 的其他版本消息。
- 其他命令里的版本号写法。
- retrack 的行为本身，包括目标解析、`--deny-jump`、`--fork` 和 `--only-index` 的规则。
- 新增退出码。失败路径不变，`src/exit_codes/explain.rs` 不动。
- 把旧版本号或方向写进 retrack 以外的命令。

## Revisions

| Date       | Base    | What changed                                                                                                                |
| ---------- | ------- | --------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-07 | 17d3108 | 基线从 37ee390 移到 17d3108；工作树已干净。`tests/cli/src/main.rs` 有漂移，S4 的行号按当前树是 4342、4351、4355。           |
| 2026-12-07 | 17d3108 | S2 的 C# 侧改落在 `RetrackResult` 和 `WorkspaceWriter.Retrack`；`VaultWriter.RetrackFile` 返回 `WriteRestore`，没有新字段。 |

## Open questions
