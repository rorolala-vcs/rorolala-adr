---
base-commit: aead5a75
date: 2026-12-11
work-on: wip/sync-rewind
---

# `rola sync --rewind-path` / `--rewind-all`: publishing a version behind the Vault's

> Status: carried out on `wip/sync-rewind`. The steps below say what was done, and the Revisions
> table records where the work departed from the plan.
>
> This plan supersedes `todo/draft-sync-force-up/README.md` and issue #10, which named the flag
> `--force-up`. The name is the one thing that changed: the mechanism is the one the draft sketches.

## Goal

Let `rola sync` send a local version that stands behind the Vault's, so a run that resets a record
(`rola retrack .`, or a retrack of one path) can publish that reset. The default stays as it is: a
local version behind the Vault's is pulled down, never sent up, and a run that says nothing cannot
move the Vault's version backwards.

## Decisions

| Decision          | Value                                                            | Why                                                                                                              |
| ----------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Flag names        | `--rewind-path <PATH>` and `--rewind-all`, refused together      | One name cannot be both a switch and a value here (see below), and `--force-up` reads as pushing a newer version |
| Rewind scope      | One path, or every entry this account holds                      | The root tree reset is the motivating case, and a whole retrack is the other one                                 |
| Global `--force`  | Not the switch; it answers the prompt instead                    | `--force` already means "past a refusal", and a rewind is a direction rather than a refusal                      |
| `Kind`            | A new `Kind::Rewind`, word `rewind`                              | The plan, `--json` and a GUI have to show a rewind as a rewind; reusing `send` would hide it                     |
| Eligibility       | Only a local version proven to be on the chain below the Vault's | An unprovable relation must never overwrite what this side cannot compare                                        |
| Ownership         | Only the holder; one path named and not held is `refused`        | A run that pointed at one entry is told whose it is; `--rewind-all` lets it come down as it would anyway         |
| Changed file here | Stays `blocked`                                                  | The rule stays one rule: a file changed here that the Vault is ahead on is refused                               |
| Content           | None moved                                                       | A version below the Vault's is already in the Vault's store and index                                            |
| Confirmation      | One prompt when a plan holds a rewind; `--dry-run` never asks    | Moving shared history back is the one thing a reader should see before it happens                                |
| Exit codes        | `231` for the argument refusals; no new byte                     | `232` to `239` are free, so a distinct code can be added later without reshaping anything                        |
| C ABI and Desktop | Not in this plan                                                 | A switch nothing calls would break every C caller and the C# binding for no gain                                 |
| Book              | `book/concepts/ownership.md`                                     | The rule is who may move a version, which is the page that states what holding an entry means                    |

## Current state

### The Vault already accepts a version below its own

`set_remote` (`modules/daemon/src/actions/layout_remote.rs:830-859`) reads a `uuid` and a `version`,
checks that the account holds the entry, and writes `data.renewed(owner, version)` through
`Batch::update_entry` (`modules/layout/src/layout.rs:696-703`). Neither reads the chain. Nothing in
the store, the index or the protocol refuses a lower version, so a rewind needs no new action, no new
request and no daemon change. The batch a sync writes is `ActionWriteRemoteEntries`
(`modules/daemon/src/actions/write_remote_entries.rs:67`), and its `RemoteSet` already carries
nothing but a `uuid` and a `version`.

### The plan can never name it

`decide` (`src/write/sync.rs:519-547`) maps a relation to a `Kind`, and
`Relation::RemoteAhead => Kind::Receive` (`:538`) is the only arm that arm can reach. The sync's own
`forced` (`SyncRequest.forced`, `:849-868`, and `SyncInput.forced`, `:889-902`) only reaches
`Kind::Diverged`. `kept` (`:504-516`) files `Kind::Send` under `Direction::Up`, so a rewind that is
planned as an up move needs an arm there too.

The relation itself is one variable short: `Relations::relation` (`:670-695`) answers `RemoteAhead`
both when the Vault's version is on the chain above the local one and when the Vault's version is not
in this index at all (`:678-685`, and the comment on `:554`). Only the first may be rewound, so the
plan has to ask the chain a second question rather than read the relation twice.

### A rewind moves no content

`content_of` (`src/write/sync_apply.rs:623-683`) names what crosses: a `Receive` pulls the Vault's
chain down, and a `Send` pushes this side's chain up with `expand_all` (`src/write/sync.rs:746-790`).
A version below the Vault's is already reachable from the Vault's own head, so it is already in the
Vault's index and store: a collecting run keeps it. A rewind therefore moves no object, and
`Sources::send` on an empty list is already a no-op (`src/fetch.rs:240-247`).

### mingling cannot spell one flag in two shapes

The pinned crates are `mingling` 0.7.0 (git tag `unreleased`) and `arg-picker` 0.4.0 (`Cargo.lock`).
`Option<S>` picks as `PickerArgAttr::Single`, and `pick_with` answers `Parsed(None)` when
`seek_single_with` finds no value (`arg-picker-0.4.0/src/pickable/single_pickable.rs:57-100`). That
function answers `None` for a named flag with no word after it
(`arg-picker-0.4.0/src/parselib/utils.rs:62-73`), so a bare `--force-up` and no `--force-up` at all
are the same value. `PickerArgAttr` has no variant for a value that may be absent (`src/arg.rs:404-432`).
A bare `--force-up` would be a silent no-op, which is worse than a second name.

### The exit code byte

`EC_ERR_SYNC` is 230 and `EC_ERR_SYNC_ARGUMENT` is 231 (`app/cli/rola/src/exit_codes.rs:388-391`).
232 to 239 are unused, so the block is not as full as the draft feared, and the argument refusals fit
in 231 without spending one.

## Proposed semantics

### What a rewind is

A `Uuid` both Layouts hold, where
`Relations::descends(vault_version, local_version)` is true and this account holds it. The Vault's
entry is set to the local version. The local Layout, the tree, the index and the store are not
written, because they already say what the run is publishing.

The path is read the way every other path is read, in the local Layout. A path only the Vault names
has no local version to send, so it stays `remote_only`. `--rewind-all` reads the same eligibility
for every entry and takes no paths.

### What each relation becomes

| Local beside the Vault's                   | Tree         | Default       | `--rewind-path` / `--rewind-all`           |
| ------------------------------------------ | ------------ | ------------- | ------------------------------------------ |
| the local version is on the chain below it | agrees       | `receive`     | `rewind`                                   |
| the same                                   | changed here | `blocked`     | `blocked`                                  |
| the Vault's version is on the chain below  | any          | `send`        | `send`                                     |
| neither is below the other                 | any          | `diverged`    | `diverged`, and only `--force` may send it |
| the Vault's version is not in this index   | any          | `receive`     | `receive`, since neither is proven         |
| this account does not hold it              | any          | `refused`     | `refused`                                  |
| only the Vault holds the `Uuid`            | absent       | `remote_only` | `remote_only`                              |
| only this Layout holds it                  | present      | `create`      | `create`                                   |

`--rewind-all` and `--rewind-path` are up moves, so `--up-only` is compatible and `--down-only` is
refused. `--no-layout` is refused with either, because a run that reads no Layout has no plan for a
rewind to be part of.

### What a rewind does not do

- It does not touch the tree, the index or the store.
- It does not move a version that is not proven below the Vault's.
- It does not move an entry another account holds.
- It does not remove the newer versions: they stay in the Vault's index and store, so a later `bring`
  or `retrack` can reach them. The book says so, since a reader will ask.
- It does not publish a waiting merge. A rewind writes no content, so a variant waiting to be joined
  is untouched; joining it later makes a divergence the next sync reports as `diverged`, which is the
  answer a reader already knows.

### Confirmation

A plan holding at least one rewind prints those rows before anything is written, then asks once with
`ResConfirm::ask::<YesConfirm>` (the shape `storage sync-all` uses,
`app/cli/rola/src/storage/cmd_storage_sync_all.rs:203-207`). `--force` answers it, a `--dry-run`
never asks, and a run whose stdin is closed answers no (`mingling/src/res/confirm.rs:117-160`), which
leaves the Workspace untouched and returns `EC_CANCELLED`, the code a declined storage sync returns.

`--rewind-all` with nothing eligible is not an error: it is a sync with no rewind in its plan. It
says so on stderr once, so a reader who expected a rewind is not left guessing.

## User-facing text

New keys in `app/cli/rola/i18n/cmd_sync.yml`:

```text
sync.help, the two lines added to :FLAGS, after (--force)
en: (--rewind-all) "Move back every entry this account holds whose local version is below the Vault's"
    (--rewind-path <PATH>) "Move back the entry at PATH when its local version is below the Vault's"
zh-CN: (--rewind-all) "回退本账号持有的、本地版本位于保险库版本之下的所有条目"
    (--rewind-path <PATH>) "回退 PATH 的条目，当它的本地版本位于保险库版本之下时"

sync.complete.rewind_all
en: Move back every entry this account holds that is behind the Vault
zh-CN: 回退本账号持有的、落后于保险库的所有条目

sync.complete.rewind_path
en: Move back the entry at this path when it is behind the Vault
zh-CN: 回退该路径的条目，当它落后于保险库时

sync.confirm_rewind
en: "%{count} entries would move back in the Vault, and their newer versions stay in its history. Continue? [y/n] "
zh-CN: "%{count} 个条目将在保险库中被回退，它们更新的版本会留在保险库的历史里。是否继续？[y/n] "

sync.hint_no_rewind
en: Nothing behind the Vault was named, so no entry was moved back
zh-CN: 没有指名任何落后于保险库的条目，因此没有条目被回退

sync.hint_no_rewind_help
en: Run `rola sync --dry-run` to read what the Vault holds beside this Layout
zh-CN: 运行 `rola sync --dry-run` 查看保险库与本布局各自持有的内容

sync.write_rewind
en: the version is below the Vault's, so only `--rewind-path` or `--rewind-all` moves it back
zh-CN: 该版本位于保险库版本之下，只有 `--rewind-path` 或 `--rewind-all` 能把它回退

sync.err_rewind_argument
en: "`--rewind-path` and `--rewind-all` cannot be used with the arguments named"
zh-CN: "`--rewind-path` 与 `--rewind-all` 不能与已给出的参数同时使用"

sync.err_rewind_argument_help
en: |
  Name at most one of `--rewind-path` and `--rewind-all`, not beside `--down-only`, and drop
  `--no-layout` so the Vault's Layout is read
zh-CN: |
  请只给出 `--rewind-path` 与 `--rewind-all` 中的一个，不要与 `--down-only` 同时使用，
  并去掉 `--no-layout` 以读取保险库的布局
```

The plan table's kind word is `rewind`, the same word `--json` writes, which is what `kind_token`
already promises (`app/cli/rola/src/cmd_sync.rs:980-995`).

## Steps

### S1. Name a rewind in the plan

- **Files**: `src/write/sync.rs:122` (`Kind`), `:146` (`word`), `:161` (`from_word`), `:504` (`kept`),
  `:519` (`decide`), `:389-398` (where the kind is chosen), `:233` (`plan`), `:849` (`SyncRequest`),
  `:889` (`SyncInput`), `:904` (`From<SyncInput>`).
- **Change**:
  - Add `Kind::Rewind` with the word `rewind`, and read it back in `from_word` (a build that meets a
    word it does not know already refuses it, so nothing else changes). An entry that
    `--rewind-path` named and may not move back is `Refused`, since the run pointed at that one;
    `--rewind-all` leaves it a `Receive`, which is what the run would have done without the flag.
  - Add `Rewind` with `Off`, `Every` and `Only(LayoutPath)` and a `names` that answers whether a
    path is the one named. It is `Clone` rather than `Copy`, because it holds a path, and so is the
    command's `StateSync`.
  - `plan` takes a `Rewind` beside `forced`, and passes it down through `local_entries`.
  - `decide` takes one more `bool`: whether the local version was proven below the Vault's. The
    `RemoteAhead` arm answers `Rewind` when it is true and `Receive` when it is false.
  - The proof is one more walk in `local_entries`, `relations.descends(&held.version(), &data.version())`,
    asked only when the selector names the entry and the relation is `RemoteAhead`. `Relations`
    already remembers each walk, so `--rewind-all` costs one read per version, not one per entry.
  - `kept` files `Kind::Rewind` under `Direction::Up`.
  - The `Blocked` rule stays: a `Rewind` for a file changed here is `Blocked`, the same as a
    `Receive`.
  - `SyncRequest` gains `rewind_all: bool` and `rewind_path: Option<String>`, both `#[serde(default)]`,
    and `From<SyncInput>` carries them. The request keeps the flags flat, since it is the flags as a
    document; `plan` reads them into a `Rewind`.
  - `sync_at` (the one-shot export, `src/write/sync_apply.rs:1276`) passes `Rewind::Off`, which is
    what keeps it byte for byte what it was.
- **Verify**: `cargo test -p librorolala sync`; the cases to extend are
  `which_side_is_ahead_decides_what_an_entry_is` (`:1622`), `every_word_a_plan_reports_an_entry_by_is_read_back`
  (`:1794`) and `a_direction_keeps_only_the_actions_it_names` (`:1777`).
- **Status**: done

### S2. Carry a rewind out

- **Files**: `src/write/sync_apply.rs:131` (`Options`), `:623` (`content_of`), `:956` (`apply_entries`,
  the arm at `:992`), `:1198` (`remember_written`, the arm at `:1237`), `Messages` (`:140-184`);
  the `Options` built at `src/write/sync.rs:1351` and at `app/cli/rola/src/cmd_sync.rs:580`.
- **Change**:
  - `Options` gains `rewind: bool`, the mirror of `forced`: whether the run may move a version back.
  - `content_of` pushes nothing for `Kind::Rewind`. The `push` match answers `false`, which the
    `!pull && !push` guard already turns into no keys.
  - `apply_entries` puts a `Rewind` in `sets` the way a `Send` goes, and refuses it when
    `options.rewind` is false, with `messages.rewind`, mirroring the `Diverged` gate on `:992-997`.
  - `remember_written` sets the cached copy's version for a `Rewind` as it does for a `Send`, so the
    fetched copy goes on agreeing with the Vault.
  - `Messages` gains `rewind`, and both `Default` (`:167-184`) and the command (`cmd_sync.rs:560-572`)
    fill it.
  - The index exchange and `--no-index` are untouched: a rewind names no object the Vault lacks.
- **Verify**: `cargo test -p librorolala sync_apply`; a unit test beside `an_entry_that_may_not_move_is_reported`
  (`:2223`) for both the allowed and the refused path.
- **Status**: done

### S3. The two flags, and the prompt

- **Files**: `app/cli/rola/src/cmd_sync.rs:71-89` (the arg consts), `:153` (`#[command]`), `:168`
  (the picks), `:183-203` (the refusals), `:220` (`StateSync`), `:245` (`handle_sync`), `:343`
  (the dry run), `:403` (`done`), `:420` (`planned`), `:782` (`ResultSyncPlan`), `:809` (the
  renderer), `:983` (`kind_token`), `:105-127` (completion); `app/cli/rola/src/complete.rs`;
  `app/cli/rola/i18n/cmd_sync.yml`.
- **Change**:
  - `ARG_REWIND_ALL` is a `Flag` and `ARG_REWIND_PATH` an `Option<String>`; `StateSync` holds the
    `Rewind` the two make.
  - The refusals: both together, either beside `--down-only`, either beside `--no-layout`, each the
    new `ErrorSyncRewindArgument` rendered with `EC_ERR_SYNC_ARGUMENT`.
  - `handle_sync` injects `confirm: &ResConfirm`. When the plan holds a rewind, not `--dry-run`, not
    `--force`, it prints those rows (the table the `--dry-run` renderer draws, narrowed to `Rewind`)
    and asks `sync.confirm_rewind`; a no returns `ResultSyncDeclined` with `EC_CANCELLED`.
  - `kind_token` gains `rewind`, which is the word `--json` writes and the word the table draws. The
    selector itself is not echoed in the result: every entry's kind already says what moves, and a
    field of its own would be a second answer to one question.
  - A plan built from a `--rewind-*` flag with no `Rewind` entry prints `sync.hint_no_rewind` on
    stderr, the way `hint_root_name` is printed at `:873-879`.
  - Completion offers both flags, their text from the two `sync.complete.*` keys, and the path after
    `--rewind-path` from `complete::layout_paths` (`app/cli/rola/src/complete.rs:217`).
  - The `sync.help` document gains the two `:FLAGS` lines, since the usage line lists every flag the
    command accepts.
- **Verify**: `cargo check -p rola`; `rola sync --help`; `rola sync --json --dry-run --rewind-all`;
  `cargo ci i18n`.
- **Status**: done

### S4. Book and changelog

- **Files**: `book/concepts/workspace.md` (the sync contract), `dev/CHANGELOG-DETAILS.md` through
  `cargo changelog`, `CHANGELOG.md` as it is generated.
- **Change**: the book gains a paragraph saying a sync may move an entry back when the run asks for
  it, that only the holder may, that only a proven ancestor may, and that the newer versions stay
  reachable. The changelog gains a `Feature` entry under `0.5.0 (Unreleased)` naming the two flags,
  written through the `changelog-entry` skill.
- **Verify**: `cargo changelog`; `cargo ci doc`; read the book page against S1 and S2.
- **Status**: done

### S5. A rewind crosses, in the suite that already moves a pointer back

- **Files**: `tests/sync-chain/src/main.rs`.
- **Change**: the suite already makes two versions, syncs them, and has a second Workspace bring them
  in and move its pointer back. Add the step a user meets: `retrack` the pointer back, then
  `rola sync --rewind-path hero.psd --dry-run --json` and the same run again, which a suite cannot
  answer and which is therefore declined; then `--force`, which moves the Vault's entry back, and a
  third Workspace bringing the version the Vault now holds. Cover `--rewind-all` finding nothing
  after that, and a fourth Workspace acting as a second member whose `--rewind-path` over an entry
  the first member holds is refused with 230. The member that check admits chooses the machine's
  account, so it runs last; every run after it would act as the other member.
- **Verify**: the suite's own runner with `ROLA_BIN_DIR` pointing at the release programs, then
  `cargo ci integration-test`.
- **Status**: done

## Verification

Run in this order, and do not report done before all of them pass:

1. `cargo ci fmt-check`
2. `cargo ci i18n`
3. `cargo ci test`
4. `cargo ci clippy`
5. `cargo ci doc`
6. `cargo ci generated`
7. `cargo ci integration-test`

`tests/ffi-c` is not in the gate here, because no exported type changes. `cargo dev export-cli`
follows the CLI change.

What the gate came to on `wip/sync-rewind`: fmt-check, i18n, clippy, doc and generated pass, and so
do `cargo test -p librorolala -p rola` (420 and 116), `tests/sync-chain` (22 of 22) and
`tests/layout-remote` (154 of 154). The last of those is what caught the only bug this plan produced:
the refusal for `--no-layout` fired on every run that named no rewind, so a plain
`rola sync --no-layout` was refused. The condition now asks whether a rewind was named at all.

`cargo ci integration-test` is red on `tests/layout`, and `cargo ci test` on one unit test, both on
this machine only and neither reachable from this change: `it-layout` spawns itself as concurrent
writers over one Layout and Windows answers `opening the layout: Access is denied (os error 5)`,
while `rorolala-workspace` has no dependency on `librorolala` and
`init::tests::a_workspace_from_before_one_layout_adopts_the_layout_it_worked_in` fails with
`Os { code: 267, kind: NotADirectory }`, which a rerun repeats.

## Out of scope

- The C ABI: `RolaWriteSyncRequest` and `rola_write_sync` keep their fields. Widening either breaks
  every C caller, the generated header, `dev/bindgen`, the C# binding and `tests/ffi-c/ffi-write-sync`
  for a switch no caller sets. It also cannot be done halfway: `request_apply` re-plans with the same
  request and compares kinds (`src/write/sync_apply.rs:1518-1529`), so a plan made with a rewind and
  applied without one is refused. The field and the plan have to arrive together or not at all.
- `modules/rola-sharp`, and the Desktop. The dock's switch at
  `app/desktop/Plugins/FileSystemPlugin/DirectoryDock.cs:928` is the directory follow toggle, not a
  write sync, so nothing in the window can publish a rewind today.
- Reaching a rewind without the Layout, and publishing a rewind through `storage`.
- A pattern instead of one path for `--rewind-path`. One exact path is what the root tree reset needs.

## Found but not handled

- The command refuses a plan holding `Blocked` before anything is written and has no way past it
  (`app/cli/rola/src/cmd_sync.rs:358-364`), while `request_apply` lets `--force` through
  (`src/write/sync_apply.rs:1588`). The two disagree about `--force` today. This plan does not change
  that, and a `--rewind-all` run inherits the stricter one.
- `--force` answers two questions at once: it lets a `Diverged` entry up and it answers the rewind
  prompt. That is the global flag's established meaning, so it is stated rather than changed.

## Revisions

| Date       | Base     | What changed                                                                       |
| ---------- | -------- | ---------------------------------------------------------------------------------- |
| 2026-12-11 | aead5a75 | First plan from issue #10 and the draft, with the code read and the names settled. |
| 2026-12-11 | aead5a75 | Carried out on `wip/sync-rewind`. The book paragraph went to `concepts/ownership.md`, where who may move an entry already lives, rather than to `concepts/workspace.md`. An entry named by path and held by another account is `Refused`; one `--rewind-all` finds is pulled down as it would be anyway, since refusing a whole run because a Vault is shared is not what the flag asked for. The confirmation key is `sync.confirm_rewind`, and the argument refusal is a new `ErrorSyncRewindArgument` on `EC_ERR_SYNC_ARGUMENT`. |

## Resolved questions

Numbered as the draft numbered them.

1. Flag name and scope: `--rewind-all` and `--rewind-path <PATH>`, refused together. One name cannot
   carry both shapes (see above), `--force-up` reads as pushing a newer version, and both scopes are
   kept because the root tree needs one path and a whole retrack needs every entry.
2. `Kind`: a new `Kind::Rewind` and the word `rewind`. The word is read back by `from_word`, so a
   build that does not know it refuses a plan that names it rather than guessing.
3. Ownership: an entry another account holds is `Refused`. The Vault refuses the write as well
   (`layout_remote.rs:847-849`), so no separate rule is invented.
4. Confirmation: one prompt when a plan holds a rewind, `--force` answers it, `--dry-run` never asks,
   and a declined run writes nothing and returns `EC_CANCELLED`.
5. GUI: not in this plan, and not in the C ABI either (see Out of scope).
6. C ABI: deferred whole, with the reason above.
7. Exit codes: `EC_ERR_SYNC_ARGUMENT` (231) for the argument refusals, nothing new. 232 to 239 are
   free if a distinct code is wanted later.
8. Remote only and blocked: an entry only the Vault holds stays `remote_only`, since it has no local
   version to send, and a Vault version this index does not hold is never rewritten, since neither
   side can be proven below the other.
9. History: the newer versions stay in the Vault's index and store, reachable by a later `bring` or
   `retrack`. The book states it.
10. A waiting merge: a rewind writes no content, so a variant waiting to be joined is untouched, and
    joining it afterwards makes a divergence the next sync reports. A changed file here is the case
    the existing `Blocked` rule covers, and the rule stays one rule.

## Open questions
