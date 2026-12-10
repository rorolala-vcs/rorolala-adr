# Action ids and the wire format

The audit S1 of `README.md` asks for: what an action id is today, where it travels, how wide it is,
and what the id limit really is. Written against `3962068e`.

## The actions today

| id   | API name (S2)    | file                                        |
| ---- | ---------------- | ------------------------------------------- |
| 0    | handshake        | `modules/daemon/src/actions/handshake.rs`   |
| 1    | sync-all         | `modules/daemon/src/actions/sync_all.rs`    |
| 2    | sync-index-all   | `modules/daemon/src/actions/sync_index.rs`  |
| 3    | none             | registry hole                               |
| 4    | none             | registry hole                               |
| 5    | none             | registry hole                               |
| 6    | ls-remote        | `modules/daemon/src/actions/ls_remote.rs`   |
| 7    | sync-hashes      | `modules/daemon/src/actions/sync_hashes.rs` |
| 8    | list-remote-index | `modules/daemon/src/actions/list_remote_index.rs` |
| 9    | read-remote-index | `modules/daemon/src/actions/read_remote_index.rs` |
| 10   | fetch-layout     | `modules/daemon/src/actions/fetch_layout.rs` |
| 11   | request-ownership | `modules/daemon/src/actions/request_ownership.rs` |
| 12   | giveup-ownership | `modules/daemon/src/actions/giveup_ownership.rs` |
| 13   | move-remote-path | `modules/daemon/src/actions/move_remote_path.rs` |
| 14   | create-remote-entry | `modules/daemon/src/actions/create_remote_entry.rs` |
| 15   | set-remote-version | `modules/daemon/src/actions/set_remote_version.rs` |
| 16   | write-remote-entries | `modules/daemon/src/actions/write_remote_entries.rs` |
| 17   | bring-remote-index | `modules/daemon/src/actions/bring_remote_index.rs` |
| 18   | fetch-ignore-rules | `modules/daemon/src/actions/fetch_ignore_rules.rs` |
| 19   | remove-remote-path | `modules/daemon/src/actions/remove_remote_path.rs` |
| 20   | sync-tree        | `modules/daemon/src/actions/sync_tree.rs`   |

The next free id is `21`. The API names above are the action files' names, which is what S2 writes
into `Action::API`; no existing id moves.

## What an id is, and how wide

| Place | Type | Bytes on the wire |
| ----- | ---- | ----------------- |
| `Action::ID` | `u32` | none, it is compiled in |
| `Action::get_id` | `u32` | none |
| `wire::Request.id` | `u32` | the field's bincode2 encoding, inside a framed value |
| `wire::confirmation` | `fn(u32) -> [u8; 2]` | exactly 2 |
| `wire::read_confirmation` | `-> [u8; 2]` | exactly 2 |
| `ActionError::UnknownAction` | `u32` | none, it is a local failure |
| registry | `Vec<Option<Box<dyn ActionEntry>>>` | none, indexed by id |

- `wire::Request` is `Encodable` (bincode2) and crosses as a frame: a four-byte length, then the
  encoding (`modules/daemon/src/wire.rs:10-13`, `:54-65`). Its `id` is a `u32` field of that
  encoding, so the bytes it takes are bincode2's, not a fixed four.
- The confirmation is the one place a width is fixed: two bytes, the low two of the id, big endian
  (`modules/daemon/src/wire.rs:42-52`). Its own comment says it is enough only while ids stay small.
- `Session::run` writes `A::ID` in the request and then compares the two bytes the peer wrote with
  `confirmation(A::ID)`; a difference is `ActionError::UnknownAction(A::ID)`
  (`modules/daemon/src/action.rs:218-230`).
- `begin.rs` writes the confirmation of `request.id` and dispatches `request.id`
  (`modules/daemon/src/begin.rs:787`, `:801`).
- `do_action_with` reads the registry slot the id names; a hole or a slot past the end is
  `UnknownAction(id)` (`modules/daemon/src/registry.rs:91-99`). Holes are kept on purpose: the
  registry is laid out by id (`:62-99`).
- `build.rs` parses `const ID: u32 = <n>;` out of each `impl Action` (`action_id`,
  `modules/daemon/build.rs:567-579`), refuses two actions with one id (`ensure_unique_ids`,
  `:759-773`), and writes the registry rows by id (`registry_rows`, `:779-796`).
- The handshake crosses a `String` greeting and a `String` answer; it carries no version and no
  list of what either side can run (`modules/daemon/src/actions/handshake.rs:28-70`).

## Every place an id is read or written

```text
modules/protocol/src/action.rs        const ID, get_id
modules/protocol/src/error.rs         UnknownAction(u32)
modules/daemon/src/wire.rs            Request.id, confirmation, read_confirmation, write_confirmation
modules/daemon/src/registry.rs        do_action_with, registry rows
modules/daemon/src/begin.rs           request.id, write_confirmation
modules/daemon/src/action.rs          Session::run, the confirmation comparison
modules/daemon/src/begin_tests.rs     the confirmation assertions
modules/daemon/build.rs               action_id, ensure_unique_ids, registry_rows
app/cli/rola/src/error/action.rs      renders UnknownAction
```

## Verdict

The user asked for a limit that grows from u8 to u16. The request carries a `u32`, so the only
place that behaves like the older limit is the two-byte confirmation. The limit is made real by
narrowing all of it:

- `Action::ID` and `get_id` become `u16`; the largest id is `65535`.
- `wire::Request.id` becomes `u16`; the confirmation stays exactly two bytes and now names the
  whole id rather than its low half.
- `ActionError::UnknownAction` carries `u16`, and the CLI renderer follows.
- `build.rs` refuses an id above `65535` at build time; `do_action_with` takes `u16`, so a value
  beyond it cannot even be named at runtime.

The existing ids `0` to `20` and the holes `3`, `4`, `5` are unchanged.
