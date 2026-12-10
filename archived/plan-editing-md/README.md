---
base-commit: 183584a
date: 2026-12-06
work-on: wip/cli-visual
---

# EDITING.md 的显示方式：首行 GLOBAL，路径行内填写

## Goal

`rola track` 打开的 `EDITING.md` 以第一行作为 GLOBAL 消息输入处，第二行起是说明注释，随后每个 subject 一行 `path : 单独消息`；只有一个 subject 时，文件只有第一行和身份说明，没有单独消息提示，也没有路径行。消息的拼接规则不变：GLOBAL 与单独消息仍按 `: ` 拼接，单独消息开头的 `!` 仍表示只用自己的消息，总长度仍受 256 字节限制，超长或缺失时仍重开编辑器并显示警告。`rola tree desc` 继续使用它自己的编辑文件头，不受影响。

## Decisions

| Decision   | Value                                                                                                                               | Why                                          |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| 第一行     | 留空，用户直接写 GLOBAL                                                                                                             | 用户确认；占位符可能被原样保存为消息         |
| 每条消息   | 一行                                                                                                                                | 用户确认；避免在多行之间跳转                 |
| 单条目     | 不写第二条提示，不写路径行；第一行就是唯一消息                                                                                      | 用户确认                                     |
| 路径行     | `subject.path` + `:` + 单独消息                                                                                                     | 用户给出的格式                               |
| 解析       | 第一行永远是 GLOBAL；从第二行起，`#` 开头才是注释；路径行按已知 subject 的最长路径匹配；未知行忽略                                  | 第一行是输入地；路径可能含冒号；保持现有容错 |
| 重开       | `edit_messages` 保存解析到的 GLOBAL，下一轮写回第一行                                                                               | 避免某个文件超长时丢掉用户写好的 GLOBAL      |
| 账户与数量 | `creator_name` 和 `subjects.len()` 传入模板                                                                                         | 身份注释要写账户名和 subject 数              |
| 单条目说明 | 用 `track.editing_intro_one` 点名 `subject.path`，不写数量                                                                          | 用户确认；单个文件时直接看到路径             |
| 换行       | 编辑文件里的每条消息一行；预填值中的换行在写入前换成空格                                                                            | 编辑文件不再支持多行，预填也必须能回读       |
| i18n       | 新增 `track.editing_intro`、`track.editing_intro_one`、`track.editing_own`；删除 `editing_header`、`editing_global`、`editing_file` | 旧的分节标题不再出现                         |
| 范围       | 只改 `rola track`；`tree desc` 及其 `tree.desc.editing_header` 不动                                                                 | 用户确认                                     |
| 分支       | `wip/cli-visual`                                                                                                                    | 当前分支                                     |

## User-facing text

`track.editing_intro`：

```yaml
en: "Tracking %{count} file(s) as `%{creator}`. Leave the message on the first line."
zh-CN: "将以 `%{creator}` 的身份追踪 %{count} 个文件，请留下消息"
```

`track.editing_intro_one`：

```yaml
en: "Tracking file `%{path}` as `%{creator}`. Leave the message on the first line."
zh-CN: "将以 `%{creator}` 的身份追踪文件 `%{path}`，请留下消息"
```

`track.editing_own`：

```yaml
en: "Write after a path below to add a message for that file alone."
zh-CN: "在后方条目后编写内容可以追加单独的信息"
```

多个 subject 时，文件其余部分如下，第一行是 GLOBAL，打开时为空。`<GLOBAL>` 只是示意这个位置，不是字面文本：

```text
<GLOBAL>
# Tracking 3 file(s) as `catilgrass`. Leave the message on the first line.
# Write after a path below to add a message for that file alone.

/a/b/c :
/d/e/f : 修改名字
```

只有一个 subject 时，不写第二条提示，也不写路径行：

```text
<GLOBAL>
# Tracking file `a/b/c` as `catilgrass`. Leave the message on the first line.
```

有警告时，警告写在第 1 行之后、身份说明之前，仍是注释：

```text
<GLOBAL>
# == `a/b/c` has no description, please write a message for it
# Tracking 3 file(s) as `catilgrass`. Leave the message on the first line.
# Write after a path below to add a message for that file alone.

/a/b/c :
/d/e/f : 修改名字
```

`N` 取 `subjects.len()`。`track` 把一棵树也当作一个 subject，所以树也计入 N；多个 subject 时文案按用户给出的说法称“文件”。只有一个 subject 时用 `track.editing_intro_one`，点名它的 `path`，不写数量。

## Starting point

计划起草时工作区在 `wip/cli-visual`，HEAD 为 `183584a`，有未提交改动。执行时用户已提交并清理，实际起点是 `b6d8fbf`；这 3 个提交没有碰本计划要改的两个文件。本文行号按当前工作区读取。

## Steps

### S1. 替换编辑器的 i18n 文案

- **Files**: `app/cli/rola/i18n/cmd_track.yml:62-88`
- **Change**:
  - 删除 `track.editing_header`、`track.editing_global`、`track.editing_file`，它们只被 `cmd_track.rs` 的 `template` 使用。
  - 新增 `track.editing_intro`、`track.editing_intro_one` 和 `track.editing_own`，两种语言的最终文案见 `## User-facing text`。
  - 保留 `track.editing_warning` 和 `track.editing_missing`，它们的插值和警告流程不变。
- **Verify**: `cargo ci i18n`
- **Status**: done 2026-12-06

### S2. 把账户名和 subject 数传进编辑器路径

- **Files**: `app/cli/rola/src/cmd_track.rs:431`（`decide` 调用）、`:532`（`decide`）、`:612`（`edit_messages`）、`:703`（`template`）
- **Change**:
  - `decide` 增加 `creator: &str` 参数，调用处传 `creator_name.as_str()`；`creator_name` 在 `track` 的 `:363` 取得，已经用于 `Carry`。
  - `edit_messages` 增加 `creator: &str`，继续传给 `template`。
  - `template` 的签名改为 `fn template(subjects: &[Subject], global: &str, prefill: &[String], warnings: &[String], creator: &str) -> String`。`count` 直接取 `subjects.len()`，不另外传参。
- **Verify**: `cargo check -p rola`
- **Status**: done 2026-12-06

### S3. 用首行 GLOBAL 和路径行替换旧的分节模板

- **Files**: `app/cli/rola/src/cmd_track.rs:702-729`（`template`）
- **Change**:
  - 第一行写 `global`。打开时多个 subject 的 `global` 为空；单个 subject 的初始值由 S5 从预填算出。
  - 第一行之后依次写每条警告的 `# {warning}`（警告自身以 `==` 开头），然后写身份说明：单个 subject 用 `# {t!("track.editing_intro_one", path = subject.path, creator = creator)}`，多个用 `# {t!("track.editing_intro", count = subjects.len(), creator = creator)}`。
  - 只有 `subjects.len() > 1` 时，才写 `# {t!("track.editing_own")}`、一个空行，以及每个 `{subject.path} : {own}`；`own` 取 `prefill` 的同一位置。单个 subject 不写这些。
  - 预填值和 GLOBAL 在写入前把 `\n` 和 `\r` 换成空格，保证每个输入占一行。命令行直接给 `--message` 或 `--file-message`、不打开编辑器的路径不受这一条影响。
  - 在 `template` 上方补单元测试，覆盖多个 subject、单个 subject 的身份说明包含路径、带警告时的第一行保留和注释顺序，以及预填含换行时写成一行。测试断言结构和路径行，不依赖翻译后的整句。
- **Verify**: `cargo test -p rola`
- **Status**: done 2026-12-06

### S4. 把分节解析器换成首行加路径行解析器

- **Files**: `app/cli/rola/src/cmd_track.rs:731-792`（`parse_editing`、`section_name`）、`:1400-1448`（测试）
- **Change**:
  - `parse_editing` 的签名改为 `fn parse_editing(text: &str, subjects: &[Subject]) -> (String, BTreeMap<String, String>)`。
  - 第一行始终是 GLOBAL，直接 `trim` 后返回；即使它以 `#` 开头也按消息读。
  - 从第二行起，空行跳过，`trim_start` 后以 `#` 开头的行跳过。
  - 对剩余每一行，在 `subjects` 中找路径是该行前缀、且路径之后的剩余部分（去掉前导空白）以 `:` 开头的 subject；取路径最长的一个。冒号后的内容 `trim` 后作为该 subject 的单独消息，按 `subject.key` 写入 `BTreeMap`。同一 key 出现多次时后出现的覆盖先出现的。
  - 没有匹配到已知 subject 的行忽略，保持旧格式对未知 section 的容错。
  - 删除 `section_name` 及其测试。更新测试，至少覆盖：
    - 第一行是 GLOBAL，第二行起才是注释；
    - 第一行以 `#` 开头时仍是 GLOBAL；
    - `path : message` 写入对应的 key；
    - 空消息写成空字符串；
    - 路径含冒号时仍能匹配；
    - 一个路径是另一个路径的前缀时匹配最长的一个；
    - 单个 subject 没有路径行时 GLOBAL 仍可用；
    - 未知行忽略。
  - 测试里直接构造 `Subject { tree: false, key: "abc".into(), path: "a/b/c".into(), digest: String::new() }`，沿用父模块已导入的 `Subject`。
- **Verify**: `cargo test -p rola`
- **Status**: done 2026-12-06

### S5. 在重开之间保留 GLOBAL，并处理单 subject 的预填

- **Files**: `app/cli/rola/src/cmd_track.rs:612-700`（`edit_messages`）
- **Change**:
  - 在循环前维护 `let mut global`。多个 subject 时初始为空；单个 subject 时初始为 `assemble("", prefill.first().map_or("", String::as_str)).unwrap_or_default()`，这样 `--replace` 或 `--file-message` 的预填落在第一行，开头的 `!` 仍按原规则去掉。
  - 每轮 `template(subjects, &global, &prefill, &warnings, creator)`。
  - 读取后调用 `parse_editing(&text, subjects)`，把返回的 GLOBAL 写回 `global`；`per` 仍用于逐 subject 取值和下一轮 `prefill`。
  - `wrote_nothing` 的判断改为第一行的 `global.trim().is_empty()` 且所有 `per` 为空，行为与现在一致。
  - 超长或缺失的 `warnings` 仍按 subject 生成，下一轮显示在 GLOBAL 之后。
- **Verify**: `cargo test -p rola`。完整的编辑器循环需要终端，现有集成套件不打开 `track` 的编辑器；这一层由 `template` 和 `parse_editing` 的单元测试覆盖往返。
- **Status**: done 2026-12-06

### S6. 更新 `rola track` 的文档注释

- **Files**: `app/cli/rola/src/cmd_track.rs:162-215`（`track` 的文档注释）、`:702`（`template` 的文档）
- **Change**:
  - 在 `track` 的文档里补一段：打开编辑器时，第一行是整组消息，之后每个 subject 一行 `path : 单独消息`；只有一个 subject 时没有路径行。
  - 说明消息拼接、`!` 和 256 字节限制不变。
  - 把 `template` 的文档从“group's section and one per subject”改成首行和路径行。
- **Verify**: `cargo ci doc`
- **Status**: done 2026-12-06

### S7. 记录 changelog

- **Files**: `dev/CHANGELOG-DETAILS.md`
- **Change**: 加载 `changelog-entry` skill，按它的流程运行 `cargo changelog`，添加一条 `[app] [rola]` 变更：`rola track` 的 `EDITING.md` 首行是 GLOBAL 消息，后续每个 subject 一行 `path : 单独消息`；单个 subject 不显示路径行。
- **Verify**: `cargo changelog` 的提示和 `changelog-entry` 的检查
- **Status**: done 2026-12-06

## Verification

按顺序跑本计划触及的步骤：

1. `cargo fmt --all`，然后 `cargo ci fmt-check`。
2. `cargo ci i18n`，确认新键在 `en` 和 `zh-CN` 都存在，旧键没有调用点。
3. `cargo test -p rola`，覆盖 `template`、`parse_editing` 和现有的 `assemble` 测试。
4. `cargo ci clippy`，确认新增参数没有触发 `too_many_arguments`，也没有新的 pedantic 或 nursery 告警。
5. `cargo ci doc`，因为 `track` 的公开文档注释改了。
6. `cargo ci integration-test`。`tests/tree` 的 `tree desc` 用例继续证明共享的 `EDITING.md` 路径没有被破坏；`tests/cli` 不打开 `track` 的编辑器，因为套件没有终端。
   `tests/desktop-host` 的 variant graph 用例失败是 `todo/audit-desktop-variant-graph` 记录的既有问题，与本次无关；其余套件通过。

`cargo ci generated`、`cargo ci dotnet-lint`、`cargo ci dotnet-check` 不适用：这次没有生成文件，也没有 C# 改动。提交前再跑完整的 `cargo ci check`。

## Out of scope

- `rola tree desc` 的编辑文件头、`description_of` 和 `tree.desc.editing_header`。用户确认不动。
- `tweak -i` 的 `TWEAKING.md`。它是另一张编辑表。
- 多行消息和第一行占位符。第一行留空，每条消息一行。
- 新的命令、flag、选项或退出码。
- 不打开编辑器时 `--message` 和 `--file-message` 的行为。
- `EDITING.md` 的文件名和路径，仍是 `.rola/EDITING.md`。

## Revisions

| Date       | Base    | What changed                                                             |
| ---------- | ------- | ------------------------------------------------------------------------ |
| 2026-12-06 | b6d8fbf | 单 subject 的身份说明改为点名文件路径；实际起点从 183584a 前进到 b6d8fbf |

## Open questions
