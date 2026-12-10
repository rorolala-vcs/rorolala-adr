# sync --force-up（draft）

## Status

Draft only. This is not part of `todo/plan-root-tree/`, and it is not ready for `work`. The root tree change does not alter sync's direction decision; a reset published with sync needs this proposal settled first.

## Goal

Let `rola sync` send a local version that stands behind the Vault's, the way `git push --force` moves a remote branch back. The default sync behavior stays as it is: a local version behind the Vault's is pulled down, not sent up.

## Current semantics

- `src/write/sync.rs:482` `decide` maps the relation between the local and remote versions:
  - local ahead: `Send` when this account holds the entry, `Refused` otherwise;
  - remote ahead: `Receive`;
  - apart: `Diverged` when this account holds the entry, `Refused` otherwise.
- `src/write/sync.rs:501` is the `RemoteAhead => Kind::Receive` arm. It has no way to choose a send.
- The sync's own `forced` flag (`SyncRequest`, `src/write/sync.rs:812`, and `SyncInput`, `:852`) only lets a `Diverged` entry go up. It does not touch `RemoteAhead`.
- The command's global `--force` is consumed before `sync`, and the C ABI carries the same `forced` field. The GUI sync toggle calls the same bindings.
- A root tree `retrack .` moves the local Layout entry to an older version. The next `sync` sees `RemoteAhead` and pulls the newer version back, so the reset is not published.

## Proposed interface

The shape is open, but the proposal is a sync-specific flag rather than the global `--force`:

- `rola sync --force-up` lets every entry where the local version is an ancestor of the remote version go up, when this account holds the entry.
- `rola sync --force-up <PATH>` narrows it to one path, which is the root tree case.
- `--dry-run` shows the rewinds in the plan and changes nothing.
- The default, `--up-only`, `--down-only`, and `--force` stay as they are. `--force-up` and `--down-only` are refused together.
- Only the entry's holder may rewind it. Another account's entry stays `Refused`.
- The plan shows the rewind before the confirmation. A run that is not forced and not confirmed writes nothing.

## Why this is not in the root tree change

A rewind touches every surface that reads a sync plan, not only the root tree:

| Surface | What changes |
| --- | --- |
| `app/cli/rola/src/cmd_sync.rs:152` | A flag, help, completion, i18n text, the plan renderer, and the confirmation. |
| `src/write/sync.rs` | `SyncRequest` and `SyncInput` gain the field; `decide` gains the forced-up path; `Kind` may need a distinct word, or `Send` gains a reason. |
| `src/write/sync_apply.rs` | The apply must send a version below the remote's and write the fetched copy back. |
| C ABI | `RolaWriteSyncRequest` gains a field; the generated header, `dev/bindgen`, and the C++ and C# bindings follow. |
| `tests/ffi-c/ffi-write-sync` | The C program must fill the new field and check both paths. |
| Desktop | `app/desktop/Plugins/FileSystemPlugin/DirectoryDock.cs:921` has the sync toggle; a rewind needs its own control or confirmation. |
| `modules/rola-sharp` | The generated binding and the hand-written scope surface expose the field. |
| Book and changelog | The sync contract changes, so `book/concepts/workspace.md` and the changelog record it. |

## Open questions

1. Flag name and scope: `--force-up`, `--rewind`, or a sync subcommand. Is the scope all owned entries or one path?
2. `Kind`: reuse `Send` with a forced-up reason, or add a distinct word the plan and GUI can show? The C ABI `kind` word is a contract.
3. Ownership: only the holder may rewind. Does an unowned entry become `Refused`, or does it stop the whole run?
4. Confirmation: the global `--force` already answers many prompts. Is `--force-up` itself the confirmation, or does it still ask?
5. GUI: a toggle beside the sync switch, a menu item, or only the CLI at first?
6. C ABI: a new `force_up` field on `RolaWriteSyncRequest`, or a new action that names the entry? The latter avoids widening every caller.
7. Exit codes: reuse `EC_ERR_SYNC`, or add a distinct key for a refused rewind? The byte is nearly full.
8. Remote-only and blocked entries: a rewind is about a shared UUID. What does `--force-up` do when the Vault holds a UUID this Layout does not?
9. Does a successful rewind leave the removed versions in the Vault's history, so a later `bring` or `retrack` can reach them? This is expected, but the plan must say it.
10. Should `sync --force-up` be refused while a merge is waiting or a root tree holds work that was never recorded? The current sync already refuses a changed file the Vault is ahead on; a rewind does not overwrite the local work, but the next pull would.
