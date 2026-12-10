# track: remove .rola/EDITING.md after a successful record

## Summary

`rola track` writes a scratch editing sheet to `.rola/EDITING.md`, opens the editor, reads the message back and leaves the file behind. `rola tree desc` uses the same path and also leaves it. After a successful record, the workspace keeps the last message and a comment that names the creator.

## Reproduction

After a successful `track`, inspect the file:

```sh
cat .rola/EDITING.md
```

Observed in `omg-ws`:

```text
# Tracking file `README.md` as `catilgrass`. Leave the message on the first line.
```

The report also found a message from an earlier run:

```text
ok
# Tracking file `ok` as `catilgrass`. Leave the message on the first line.
```

## Root cause

`app/cli/rola/src/cmd_track.rs:625-721` `edit_messages` writes the template, opens the editor, reads the text and parses it. It returns the messages without removing the file. The abort path and the error paths also leave it.

`app/cli/rola/src/tree/cmd_tree_desc.rs:110-130` writes the same `WORKSPACE_EDITING_PATH`, reads it and stages the description. It does not remove the file either.

`WORKSPACE_EDITING_PATH` is `./.rola/EDITING.md` (`utils/constants/src/lib.rs:35-42`). It is exported to the C ABI, but the Desktop does not read it today.

## Why it matters

- The stale text looks like work waiting to be recorded.
- The message can contain project details that the user did not intend to keep in the workspace.
- `tree desc` overwrites the same file, so two commands share a scratch path with no lifecycle contract.

## Proposal

Remove `.rola/EDITING.md` after the message has been read and parsed successfully. Apply the same rule to `tree desc`.

Decide the failure and abort behaviour:

- Keep the file on failure or abort as a recoverable draft, document that, and provide a way to clear it.
- Remove it on every path if it is only a temporary buffer.

## Acceptance criteria

- A successful `track` leaves no `.rola/EDITING.md`.
- A successful `tree desc` leaves no `.rola/EDITING.md`.
- The abort path has one documented behaviour and a test.
- No command reads a stale sheet from an earlier run.

## Open questions

1. Is the sheet intended as a recoverable draft? If yes, where is that documented?
2. Should `tree desc` use a different path from `track`, or share one sheet with a defined lifecycle?

## Status

Confirmed in `D:\rorolala-test\omg-ws`. The commands were not run again.
