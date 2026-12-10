---
base-commit: 08c40cfc
date: 2026-12-09
work-on: wip/layout-remote
---

# Remove the `truth@origin` spelling and reach a Vault's Layout with `--remote`

## Goal

`rola layout` has one way to read a Vault's own Layout, `--remote`, and no second spelling. `--layout`
names a local Layout only, and a name written `NAME@VAULT` is an unknown name in every command, in
the library and in the C ABI. `--remote` names the Vault the Layout being worked in tracks, with no
value of its own, and on `layout path remove` and `layout path move` it asks that Vault to change its
own Layout. The Desktop reads and writes a Vault's copy through a C ABI that takes the Vault by name
rather than through a compound Layout name. Nothing is left that parses `@` as a Layout name.

Source: `https://github.com/rorolala-vcs/rorolala-vcs/issues/11`. The issue leaves four questions
open; the answers the user gave are in `## Decisions`.

## Decisions

| Decision                        | Value                                                                                                                           | Why                                                                                                                                                                             |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--remote` on a write           | `layout path remove` and `layout path move` write through to the Vault, as `truth@VAULT` did                                    | The user chose one word with one meaning across readers and writers                                                                                                             |
| Which Vault `--remote` names    | The Vault the Layout being worked in tracks, resolved the way `rola entries --remote` resolves it; `--remote` takes no value    | The user: "`--remote` is the tracking vault, shouldn't choose"                                                                                                                  |
| `--remote` beside a Layout name | Refused with `ErrorLayoutArgument`                                                                                              | Two answers to one question, rejected where the flags are parsed                                                                                                                |
| `fetch --with`                  | Path words are read in the Layout being worked in; `--layout` leaves `rola fetch` and `rola layout fetch`                       | The user: the tracking layout is the default, and once `NAME@VAULT` is gone the flag has no second reading. Confirmed against the seven `tests/fetch-with` cases it costs       |
| C ABI read                      | `rola_layout_entries(directory, layout)` takes local names; `rola_layout_entries_remote(directory, vault)` reads the copy       | The user chose to split the surface by meaning                                                                                                                                  |
| C ABI writes                    | `rola_write_layout_move_fetched`, `_soft_delete_fetched` and `_remove_fetched_entry` take `vault` where they took `truth@VAULT` | Same reason: the parameter is a Vault, and it is named as one                                                                                                                   |
| Desktop read of a copy          | Through `rola_layout_entries_remote` in `RolaSharp`, not through the command line                                               | A place names the Vault of its address, which need not be the one the local Layout tracks                                                                                       |
| Compatibility                   | Breaking, no shim                                                                                                               | The issue asks for it                                                                                                                                                           |
| Exit codes                      | No constant added or removed; a write given `--layout truth@V` now exits `EC_NOT_EXIST` (11) instead of `EC_ERR_LAYOUT` (190)   | Only the name check is left, and `ErrorLayoutReadOnly` has no way to be reached                                                                                                 |
| Changelog                       | One `feature` entry under `0.5.0`, titled `[BREAKING!]`, saying the removal                                                     | A `--remote` that was not there is now there; the `NAME@VAULT` syntax dates from `0.4.0`, so no `(Unreleased)` entry covers it and `cargo changelog write-reset` writes a draft |

`main` is at `08c40cfc`. The first draft was written against `ea82a85`, and the nine commits that came
in between changed two files the plan reads (`tests/cli/src/main.rs`, `tests/layout-remote/src/main.rs`)
and nothing the plan changes; the line numbers below are the pulled tree's. The pull also added
`app/cli/rola/src/scratch.rs` and log lines in `modules/daemon/src/actions/layout_remote.rs`, which
neither reaches nor constrains this change.

## Current state

### The name is parsed in five places

- `app/cli/rola/src/layout.rs:209` `remote_spec` splits `NAME@VAULT`; `chosen` (`:137`) reads it as a
  fetched copy, `chosen_writable` (`:186`) refuses it with `ErrorLayoutReadOnly` (`:916`), and
  `cached_layout` (`:227`) opens `.rola/cache/readonly-layouts/<VAULT>/<LAYOUT>/`.
- `src/layout_read.rs:362` `remote_spec` is the same parse for the C ABI read; `chosen` (`:321`)
  routes it to `workspace.readonly_layout_copy`.
- `src/write/layout_remote.rs:178` `fetched` splits the name to find the Vault, and the three
  exports at `:45`, `:95` and `:129` document the argument as `truth@VAULT`.
- `src/write/fetch_with.rs:1174` `is_remote` decides whether a word is read against the disk
  (`:878`), and `:530` splits the name to report `NotCached`.
- `src/write/path.rs:73` `is_remote` refuses a `truth@VAULT`-shaped word as a path.

### Each command that used it has a different replacement

- `rola layout entries --layout truth@VAULT` reads the copy (`cmd_layout_entries.rs:151`).
- `rola layout tree-diff truth@VAULT` reads it as a positional name (`cmd_layout_tree_diff.rs:167`).
- `rola layout fetch VAULT --layout truth@VAULT --with ...` takes the Vault from the Layout name
  (`cmd_layout_fetch.rs:245`) and lets the run omit the positional.
- `rola layout path remove` and `move` ask the Vault to change its own Layout
  (`cmd_layout_path.rs:358`, `:610`).
- `rola entries --remote` builds `truth@{vault}` and hands it to the listing
  (`cmd_entries.rs:151`).
- `layout_names` offers `truth@VAULT` for every fetched copy (`complete.rs:211`).

### The C ABI and the Desktop

- `rola_layout_entries` is `layout_entries(directory, layout)` (`src/layout_read.rs:280`).
- `rola_write_layout_move_fetched`, `_soft_delete_fetched` and `_remove_fetched_entry` take a
  `layout` and split it (`src/write/layout_remote.rs`).
- `RolaSharp.LayoutScope` passes the name straight through
  (`modules/rola-sharp/LayoutScope.cs:75`), and `TruthLayoutScope` composes `truth@{vault}` (`:167`).
- `LayoutWriter.MoveFetched`, `SoftDeleteFetched` and `RemoveFetchedEntry` send `_layout.Name`
  (`modules/rola-sharp/Write/LayoutWriter.cs:422`, `:458`, `:487`).
- The plugin composes `truth@VAULT` in `LayoutPathMoveCommand.Named` and routes on `@`
  (`app/desktop/Plugins/RorolalaVCSPlugin/LayoutPathMoveCommand.cs:76`), and reads a Vault's copy by
  running `layout entries --layout truth@{vault}` (`LayoutEntriesCommand.cs:150`).
- `RolaWriteFetchRequest` carries `layout` as well (`src/write/fetch_with.rs:94`), and
  `rola-plus-plus` builds it (`modules/rola-plus-plus/include/rola_plus_plus/workspace_writer.hpp:329`,
  field at `write_request.hpp:101`).

### `fetch --with` today

`rola fetch` writes the copy, then reads the words against a Layout named by `--layout`, which is the
working Layout when the flag is absent (`cmd_layout_fetch.rs:406`). The `truth@VAULT` form is the only
way to read the Vault's paths there. `resolve_words` skips the disk lookup when it sees that form
(`src/write/fetch_with.rs:292`).

## Steps

### S1. Add `--remote` to the two readers

- **Files**: `app/cli/rola/src/layout.rs:137` (`chosen`), `:186` (`chosen_writable`),
  `:269` (`cached_vault_copy`), `app/cli/rola/src/layout/cmd_layout_entries.rs:37`, `:41`, `:113`,
  `:151`,
  `app/cli/rola/src/layout/cmd_layout_tree_diff.rs:110`, `app/cli/rola/src/complete.rs:243`,
  `app/cli/rola/src/cmd_entries.rs:37`, `:111`, `:155`.
- **Change**:
  - Declare `pub const ARG_REMOTE: PickerArg<'static, Flag> = arg![remote: Flag];` in
    `app/cli/rola/src/layout.rs`, and delete the private copy at `cmd_entries.rs:37`; `cmd_entries`
    imports the shared one.
  - Add `tracked_vault(workspace: &ResWorkspace, remote: &ResCurrentRemoteVault) -> Result<String, Next>`
    to `app/cli/rola/src/layout.rs`: `workspace.check()`, then `layout_if_there` to
    `ErrorLayoutNoCurrent`, then `layout_track` to a new `ErrorLayoutNoTrack`, then
    `remote.name_or_default(track)`.
  - Move `ErrorEntriesNoTrack` from `cmd_entries.rs:155` to `layout.rs` as `ErrorLayoutNoTrack`, with
    the keys `cmd_layout.err_no_track` and `cmd_layout.err_no_track_help`; the text is in
    `## User-facing text`.
  - `chosen` takes `remote: Option<&str>` as its fourth argument. `Some(vault)` reads
    `cached_vault_copy` through `workspace.as_ref()`, answering `ErrorLayoutShouldInWorkspace` when
    there is none, and ignores `named`. `None` is the branch that is there now. `chosen_writable`
    gains the same argument and refuses `Some` with `ErrorLayoutReadOnly` until S7.
  - `layout entries` picks `ARG_REMOTE` beside `ARG_LAYOUT`; the entry returns `ErrorLayoutArgument`
    when both are given; the handler resolves `tracked_vault` and passes `Some(&vault)` to `chosen`.
    `layout tree-diff` does the same with its positional name.
  - Completion: both commands offer `ARG_REMOTE` from `typing_flag`, answering
    `cmd_layout.complete.remote`; the `--uuid` completion in `layout entries` reads the tracked
    Vault's copy when `--remote` is among `ctx.all_words`, tested with `is_flag`.
- **Verify**: `cargo test -p rola`; `cargo ci i18n`.
- **Status**: done 2026-12-09

### S2. Make `--remote` write through on `layout path remove` and `move`

- **Files**: `app/cli/rola/src/layout/cmd_layout_path.rs:298` (`layout_path_remove`),
  `:325` (`StateLayoutPathRemove`), `:334` (`handle_layout_path_remove`), `:556`
  (`layout_path_move`), `:578` (`StateLayoutPathMove`), `:587` (`handle_layout_path_move`), `:40`.
- **Change**:
  - Both entries pick `ARG_REMOTE` beside `ARG_LAYOUT`, reject the pair with `ErrorLayoutArgument`,
    and put `remote: bool` in the two states.
  - Each handler replaces the `layout.as_deref().and_then(remote_spec)` test with the flag, calls
    `tracked_vault`, and then runs the branch that is there now with two changes: the
    `named != VAULT_LAYOUT_NAME` check goes, since the Vault keeps `truth` by construction, and
    `set_cached_removed` and `set_cached_path` are given `VAULT_LAYOUT_NAME` where they were given
    `named`. `--offline` still answers `ErrorOffline` before anything leaves the machine.
  - The doc comments at `:283` and `:547` say `--remote` where they say `--layout truth@VAULT`.
- **Verify**: `cargo test -p rola`; `cargo ci integration-test` (`tests/layout-remote` still passes
  its `truth@origin` cases, which S8 replaces).
- **Status**: done 2026-12-09

### S3. Hand `entries --remote` a Vault instead of a name

- **Files**: `app/cli/rola/src/cmd_entries.rs:116` (`handle_entries`), `:151`,
  `app/cli/rola/src/layout/cmd_layout_entries.rs:122` (`StateLayoutEntries`), `:130` (`every`),
  `:37` (`ARG_LAYOUT` doc), `app/cli/rola/src/complete.rs:199`, `:211`.
- **Change**:
  - `StateLayoutEntries` gains `remote: Option<String>`; `every` keeps its `layout` parameter and a
    second constructor `every_remote(vault: String)` sets it. `handle_layout_entries` passes the field
    to `chosen`.
  - `handle_entries` calls `tracked_vault` once and passes the name, deleting its own workspace,
    `layout_if_there`, `layout_track` and `name_or_default` block. `ErrorEntriesNoTrack` is gone with
    S1.
  - `layout_names` (`complete.rs:211`) loses the cache scan; delete it and point its five callers
    (`cmd_fetch.rs:71`, `cmd_layout_entries.rs:75`, `cmd_layout_fetch.rs:121`,
    `cmd_layout_path.rs:511`, `cmd_layout_tree_diff.rs:86`) at `workspace_layout_names`.
- **Verify**: `cargo test -p rola`; `cargo ci clippy`.
- **Status**: done 2026-12-09

### S4. Take `--layout` out of `fetch`, and read `--with` words in the working Layout

- **Files**: `app/cli/rola/src/layout/cmd_layout_fetch.rs:67`, `:160`, `:188`, `:230` (`state`),
  `:280` (`StateLayoutFetch`), `:406`, `app/cli/rola/src/cmd_fetch.rs:22`, `:70`, `:92`, `:119`,
  `src/write/fetch_with.rs:62` (`FetchWithRequest`), `:94` (`FetchInput`), `:285`, `:291`, `:518`
  (`layout_of`), `:850` (`resolve_words`), `:1174` (`is_remote`),
  `modules/rola-plus-plus/include/rola_plus_plus/write_request.hpp:101`,
  `modules/rola-plus-plus/include/rola_plus_plus/workspace_writer.hpp:329`,
  `tests/ffi-c/ffi-fetch-with/test.c:80`.
- **Change**:
  - Both entries stop picking and offering `ARG_LAYOUT`, and `state` loses its `layout` parameter,
    the `remote_spec` import and the `ErrorFetchWithVault` block at `:245`.
    `StateLayoutFetch.layout` goes.
  - `FetchWithRequest` and `FetchInput` lose `layout`; `layout_of` reads `workspace.layout()` and maps
    `LayoutError` to `FetchWithRefusal::LayoutFailed`, keeping `NoLayout` for the absent case.
    `resolve_words` loses its `remote` bool and always tries `from_disk` and then `LayoutPath::new`;
    `is_remote` and the split at `:530` go.
  - `ErrorFetchWithVault` (`:570`), its renderer and `fetch.with_vault` are deleted.
  - `rola-plus-plus`: `FetchRequest` loses `layout`, and the native initialiser passes no field for it.
  - `tests/ffi-c/ffi-fetch-with/test.c:80` drops `request.layout = "truth@origin"`; the request is the
    same shape with the field gone, and the run it makes is still refused for having no Workspace.
  - `tests/fetch-with/src/main.rs` loses the cases whose words name the Vault's paths or entries, since
    that Layout is no longer read there:
    - `:493` shallow fetch of `hero.psd`, `:529` recursive fetch of `hero.psd`, `:555` shallow fetch
      of the tree `main`, `:583` the directory `plain`, `:637` the entries of `tree_uuid`.
    - `:681` the `MIRROR` fetch whose Layout and Vault disagree, an error that no longer exists.
    - `:695` `held.psd` and `:712` `unheld.psd`, the two cases the `MIRROR` Vault was made for.
  - With them go what only they used: `MIRROR`, `MIRROR_PORT`, `HELD`, `UNHELD`, `INCOMPLETE`,
    `NO_CHAIN`, `mirror_versions` (`:839`), the mirror's `Vault::create`, `publish`, `register` and
    `serve_vault`, the `bind` at `:225`, and `nowhere.stop()` at `:720`. The depth behaviour they
    checked stays covered by the hash cases at `:327`, `:367`, `:387` and `:422`, which read no Layout.
  - `:615` (`not-there.psd`, passed over) and `:660` (both depths refused) keep their checks and lose
    only the `--layout` element.
- **Verify**: `cargo test -p librorolala`; `cargo ci integration-test` (`tests/fetch-with`).
- **Status**: done 2026-12-09

### S5. Add the C ABI read of a Vault's copy

- **Files**: `src/layout_read.rs:1` (module doc), `:258` (`layout_entries`), `:280`, `:321`
  (`chosen`), `src/write/fetch_with.rs:89` (the input's docs), `tests/ffi-c/src/main.rs:222`
  (`workspace_fixture`), `tests/ffi-c/ffi-layout/test.c:167`.
- **Change**:
  - Extract the body of `layout_entries` after the name resolves into
    `fn entries_of(layout: &LayoutRecord) -> LayoutEntries`.
  - Add `fn chosen_remote(directory: &Path, vault: &str) -> Result<LayoutRecord, LayoutReadError>`
    that locates the Workspace, reads `readonly_layout_copy(workspace, vault, VAULT_LAYOUT_NAME)`,
    and opens it with `LayoutRecord::open_existing`, answering `NotCached` when the directory is not a
    copy.
  - Add `#[lazyffi(export = rola_layout_entries_remote)] pub fn layout_entries_remote(directory: &Path, vault: &str) -> Result<LayoutEntries, LayoutReadError>`,
    documented for both readers, calling `chosen_remote` then `entries_of`. `layout_entries` keeps
    its parsing until S7, so the Desktop still builds.
  - `workspace_fixture` writes one fetched copy, by opening
    `workspace.readonly_layouts_dir("studio", VAULT_LAYOUT_NAME)` and making a Layout there with one
    entry, so the new call has something to read.
  - The C test reads that copy through `rola_layout_entries_remote(workspace, "studio")` and checks
    the entry it names, then moves the existing `NotCached` case at `:167` to the same call with
    `"alpha"`, a Vault the fixture binds and never fetches.
  - The module doc says a name is one of three things, and the copy has its own call.
- **Verify**: `cargo dev lib`; `cargo ci generated`; `cargo ci integration-test` (`tests/ffi-c`).
- **Status**: done 2026-12-09

### S6. Take a Vault in the fetched writes, and move the Desktop onto both new calls

- **Files**: `src/write/layout_remote.rs:45`, `:95`, `:129`, `:178`, `:189`,
  `modules/rola-sharp/LayoutScope.cs:6`, `:75`, `:161`, `modules/rola-sharp/Write/LayoutWriter.cs:422`,
  `:458`, `:487`, `app/desktop/Plugins/RorolalaVCSPlugin/LayoutPathMoveCommand.cs:37`, `:81`,
  `LayoutPathSoftDeleteCommand.cs:33`, `LayoutEntryRemoveCommand.cs:34`,
  `LayoutEntriesCommand.cs:112`, `:140`, `:211`, `UpstreamPlace.cs:24`, `UpstreamEntriesReading.cs:88`,
  `tests/desktop-host/UpstreamEntriesTests.cs:155`, `:269`, `tests/rola-sharp/WriteTests.cs:207`,
  `tests/ffi-c/ffi-layout/test.c:243`, `:251`, `:262`.
- **Change**:
  - `move_path_fetched`, `soft_delete_fetched` and `remove_fetched_entry` take `vault: &str`;
    `fetched` and `not_fetched` are deleted. An empty or non-plain Vault name is
    `WriteError::InvalidPath` with the reason `a Vault is named`.
  - `RolaSharp.LayoutScope` gains a `vault` field beside its `name`. `Load` calls
    `rola_layout_entries_remote(directory, vault)` when it is set and `rola_layout_entries(directory, name)`
    when it is not, so both stay one scope class and `ILayoutAccessable.Layout` keeps its type.
    `TruthLayoutScope(root, vault)` passes `("truth", null)` for the Vault's own Layout and
    `(null, vault)` for the copy. `Name` is null for a copy, and nothing reads it there after the
    writer change below.
  - `LayoutWriter.MoveFetched(vault, from, to)`, `SoftDeleteFetched(vault, path)` and
    `RemoveFetchedEntry(vault, uuid)` take the Vault and send it in the argument the native side now
    reads as one.
  - Plugin: `LayoutPathMoveCommand.Named` and the `@` route (`layout.Contains('@')`) are deleted. The
    three commands take `vault` instead of `layout`; `Move` takes `layout` for a local Layout and
    `vault` for a Vault's copy, and calls `MoveFetched` in the second case.
  - `UpstreamEntriesReading.Vault` opens `new TruthLayoutScope(directory, vault)` and answers
    `NotFetched` from `RolaReadErrorKind.NotCached`. `LayoutEntriesCommand.Upstream`,
    `UpstreamArguments`, `NotCached` and `NotCachedName` are deleted with it.
    `UpstreamSource.Layout` is deleted, with `Vault` and `Name` left as what a command is given.
  - The writer no longer tells a fetched copy from a local Layout by the name a scope holds, so the
    guard moves to the Vault name. `tests/rola-sharp/WriteTests.cs:207` keeps its question and asks it
    as one: an unbound Vault answers `Precondition`, and an empty Vault name answers `InvalidPath`.
  - `tests/ffi-c/ffi-layout/test.c:243` and `:262` pass an empty Vault name and expect
    `RolaWriteError_InvalidPath`, with the comment above them (`:240`) saying a Vault must be named;
    `:251` passes `"studio"` where it passed `"truth@studio"`.
  - `UpstreamEntriesTests` drops the `truth@origin` expectations.
- **Verify**: `cargo dev lib`; `cargo ci generated`; `cargo ci dotnet-check`; `cargo ci dotnet-lint`.
- **Status**: done 2026-12-09

### S7. Remove the `NAME@VAULT` parse and everything only it kept alive

- **Files**: `app/cli/rola/src/layout.rs:201` (`remote_spec`), `:215` (`cached_layout`), `:186`
  (`chosen_writable`), `:916` (`ErrorLayoutReadOnly`), `:293` (`is_plain_name`), `:1136` (tests),
  `src/layout_read.rs:321` (`chosen`), `:362` (`remote_spec`), `:368` (`is_plain_name`), `:546`,
  `:567` (tests), `src/write/path.rs:72` (`is_remote`), `:90` (tests),
  `app/cli/rola/src/layout/cmd_layout_path.rs:663`, `cmd_layout_entry.rs:417`,
  `cmd_layout_path_change_uuid.rs:246`, `cmd_layout_path_new_uuid.rs:139`.
- **Change**:
  - Delete `remote_spec` in both crates, `cached_layout` (its body is `cached_vault_copy` with a
    `ResWorkspace` in front), and the now-unused `is_plain_name` in each file that had one.
  - Delete `chosen_writable` and `ErrorLayoutReadOnly` with its renderer; the five callers call
    `chosen` with `remote: None`.
  - `src/layout_read.rs::chosen` keeps only the Workspace and Vault branches; the module doc says a
    name is nothing, `main` or `truth`, and a fetched copy has its own call.
  - `src/write/path.rs::is_remote` becomes `given.starts_with('@')` and is renamed `is_vault_marker`;
    its test keeps the `@remote` and `logo@2x.png` cases and expects `truth@VAULT` to be a path.
  - `tests/ffi-c/ffi-layout/test.c` gains the case that `rola_layout_entries(workspace, "truth@studio")`
    answers `Missing`, beside the case S5 added for the new call, the copy being there all the same.
- **Verify**: `cargo ci test`; `cargo ci clippy`; `cargo ci doc`.
- **Status**: done 2026-12-09

### S8. Text, suites and changelog

- **Files**: `app/cli/rola/i18n/cmd_layout.yml`, `cmd_layout_fetch.yml`, `cmd_fetch.yml`,
  `cmd_entries.yml`, `fetch.yml`, `tests/layout-remote/src/main.rs` (28 sites, `:162` through
  `:2603`, and `:464`, which builds the name once), `tests/cli/src/main.rs:4557`, `:4568`, `:4790`,
  `:4798`, `:4823`, `dev/CHANGELOG-DETAILS.md`, `CHANGELOG.md`.
- **Change**:
  - Apply the text in `## User-facing text`, delete the keys it lists as removed, and run
    `cargo ci i18n` until every key a call site names is stated.
  - `tests/layout-remote`: each `layout entries --layout truth@origin` becomes
    `layout entries --remote`; each `layout path move|remove ... --layout truth@origin` becomes
    `... --remote`, through the whole file (28 sites, `:162` to `:2603`); add one case per command
    proving that `--remote` beside `--layout` exits `EC_ERR_LAYOUT_ARGUMENT` (191).
  - `tests/layout-remote:464`: the `vault_layout` name exists only for the fetch at `:469`, so it and
    the `--layout` element beside it go. That fetch (`:465` to `:477`) is replaced by
    `rola bring BROUGHT_PATH`, which reaches the serving Vault, writes the copy, the index and the
    content in one run; the comment at `:459` that explains reading `--with` in the copy is deleted
    with it. The `serving.stop()` and the offline `bring` below keep their checks, since what they
    ask is that the content is here when the Vault is not.
  - `tests/cli`: `layout path new-uuid a.txt --layout truth@origin` (`:4557`, expectation at `:4568`)
    now exits 11 rather than 190, renamed to say the name is unknown; `empty_cache` (`:4790`) runs
    `layout entries --remote` at `:4798` and `:4823`, keeping the 192 and "has not been fetched"
    checks.
  - Changelog: `cargo changelog write-reset`, then fill `__CHANGELOG_DRAFT.md` with one `feature`
    entry under `0.5.0`, titled `[BREAKING!]`, naming the removal, the `--remote` replacement for each
    command, the `fetch --layout` removal, the two C ABI changes and the Desktop change; then
    `cargo changelog write`.
- **Verify**: `cargo ci i18n`; `cargo ci integration-test`; `cargo changelog write` (a clean run
  leaves `CHANGELOG.md` matching `dev/CHANGELOG-DETAILS.md`).
- **Status**: done 2026-12-09

## User-facing text

New and replaced strings, for `en` and `zh-CN`. The removed keys follow them.

```text
cmd_layout.complete.remote
en: Read the Vault's own Layout instead of the one being worked in
zh-CN: 读取保险库自己的布局，而非当前工作的布局

cmd_layout.entries.help, the --remote line
en: (--remote) "Read the Vault's own Layout instead of the one being worked in"
zh-CN: (--remote) "读取保险库自己的布局，而非当前工作的布局"

cmd_layout.entries.help, the --layout line
en: (--layout <NAME>) "Read the Layout listed under this name"
zh-CN: (--layout <名称>) "读取以此名称列出的布局"

cmd_layout.tree_diff.help, the --remote line
en: (--remote) "Read the Vault's own Layout instead of the one being worked in"
zh-CN: (--remote) "读取保险库自己的布局，而非当前工作的布局"

cmd_layout.remove_help, the --remote line
en: (--remote) "Ask the Vault to take the entry out of its own Layout instead of unbinding a path here"
zh-CN: (--remote) "请保险库从其自身布局中删除该条目，而非在此解除路径"

cmd_layout.remove_help, the --layout line
en: (--layout <NAME>) "Remove the path in the Layout listed under this name"
zh-CN: (--layout <名称>) "在以此名称列出的布局中删除路径"

cmd_layout.move_help, the --remote line
en: (--remote) "Ask the Vault to move the path in its own Layout instead of moving one here"
zh-CN: (--remote) "请保险库在其自身布局中移动该路径，而非在此移动"

cmd_layout.move_help, the --layout line
en: (--layout <NAME>) "Move the path in the Layout listed under this name"
zh-CN: (--layout <名称>) "在以此名称列出的布局中移动路径"

cmd_layout.err_layout_missing_help
en: A Workspace has one Layout, and it is the one being worked in; a Vault's own Layout is read with `--remote`
zh-CN: 一个工作区只有一个布局，就是当前使用的布局；保险库自己的布局用 `--remote` 读取

cmd_layout.err_no_track
en: The Layout being worked in tracks no Vault
zh-CN: 当前使用的布局没有追踪任何保险库

cmd_layout.err_no_track_help
en: Name the Vault it tracks with `rola layout set-track <VAULT>`, then try again
zh-CN: 请用 `rola layout set-track <保险库>` 指定它所追踪的保险库，然后重试

cmd_layout_fetch.help, the --with line
en: (--with <ANY>...) "Bring the content of the entries, variants or versions these paths, UUIDs or hashes name, read in the Layout being worked in; a UUID may be given by its head"
zh-CN: (--with <ANY>...) "取回这些路径、UUID 或哈希所命名的条目、变体或版本的内容，在当前的布局中读取；UUID 可以只写前几位"

cmd_fetch.help, the --with line
en: (--with <ANY>...) "Bring the content of the entries, variants or versions these paths, UUIDs or hashes name, read in the Layout being worked in"
zh-CN: (--with <ANY>...) "取回这些路径、UUID 或哈希所命名的条目、变体或版本的内容，在当前的布局中读取"
```

Both usage lines lose `[--layout <LAYOUT>]` in the same edit.

Removed keys, with no replacement:

- `cmd_layout.err_read_only`, `cmd_layout.err_read_only_help`
- `fetch.with_vault`
- `fetch.complete.layout`, `cmd_fetch.complete.layout`, `cmd_layout_fetch.complete.layout`
- `entries.err_no_track`, `entries.err_no_track_help` (moved to `cmd_layout.err_no_track` and
  `cmd_layout.err_no_track_help`)

`cmd_layout.err_not_cached` and `cmd_layout.err_not_cached_help` stay, since `--remote` answers them.

## Verification

The change reaches the CLI, `librorolala`, the C ABI, the C++ header, the C# bindings and the
Desktop, so the gate is run whole, in this order:

1. `cargo ci fmt`
2. `cargo ci i18n`
3. `cargo ci test`
4. `cargo ci clippy`
5. `cargo ci doc`
6. `cargo ci generated` (the C header, the C++ headers and `RorolalaBinding.cs` are regenerated and
   committed)
7. `cargo ci cpp-header`
8. `cargo ci integration-test` (`tests/layout`, `tests/layout-remote`, `tests/cli`,
   `tests/fetch-with`, `tests/ffi-c`, `tests/desktop-host`)
9. `cargo ci dotnet-lint`
10. `cargo ci dotnet-check`
11. `cargo dev export-cli`, `cargo dev export-lib`
12. `cargo changelog`

`cargo ci coverage` is not part of the gate and is not run.

## Out of scope

- A way to name a Vault other than the tracked one on the command line. The Desktop names one through
  the C ABI, which is where a caller that is not a run says so.
- `rola bring`, which stays the way a Vault's entry comes into a Workspace, content included. `fetch
--with` no longer names an entry of a Vault's Layout by path or `Uuid`; only hashes reach content
  without a Layout, and the working Layout reaches the entries it names.
- `layout path create`, `change-uuid` and `new-uuid` gaining a write-through. They never had one, and
  a name that looks like a copy now answers as an unknown name.
- Any compatibility shim: no warning, no alias, no second parse behind a flag.
- `modules/daemon/src/actions/layout_remote.rs`: `is_remote_path` there reads `@/removed/`, which is a
  Vault-side path marker and not a Layout name.

## Revisions

| Date       | Base     | What changed                                                                                                                                                           |
| ---------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-09 | ea82a85  | First draft, from issue #11 and the user's answers to its four open questions.                                                                                         |
| 2026-12-09 | 08c40cfc | `git pull` moved `main`; `base-commit` follows, the test line numbers are the pulled tree's, and `tests/fetch-with` states the seven cases the `--with` reading costs. |

## Open questions
