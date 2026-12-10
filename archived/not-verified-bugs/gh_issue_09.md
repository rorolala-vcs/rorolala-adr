# status: explain the editing row and use one tree dirty check

## Summary

When `rola status <PATH>` thinks the target is being edited, it draws a row of `??????? *` and does not explain it. Separately, `status` decides that a tree is dirty from its baseline, while `track` and `retrack` use the Layout's recorded version. The three commands can answer differently for the same tree.

## Current behaviour

`app/cli/rola/src/graph.rs::mood` returns `Joining` for a pending merge and `Editing` when `TopKind::Editing` is set (`app/cli/rola/src/graph.rs:265-276`). `rows` inserts a placeholder row with:

- `???????` in the version column and in the variant column.
- `???` for the creator and the message.
- `*` as the lane mark (`app/cli/rola/src/graph.rs:883-885`).

The hints above the chain (`app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:535-599`) cover the source, the holder and a pending merge. None of them explains the editing row, and `cmd_status.yml` has no key for it.

The tree dirty checks differ:

- `status`: `tree.pending()`, then `baseline_structure`, then `tree.scan`, then a diff between the baseline and the scan (`app/cli/rola/src/cmd_status.rs:1142-1181`).
- `track`: with no staged content and an existing recorded version, it returns without recording (`src/write/track.rs:2419-2429`); otherwise it compares the recorded structure with the new one (`src/write/track.rs:2447-2456`).
- `retrack`: compares the Layout's recorded structure, the staging area and the scan (`src/write/retrack.rs:2571-2598`).
- `align --restore` writes the baseline back (`src/write/align.rs:1825-1828`), which is why it clears the reported state.

## Reproduction

The report saw this state after a manual Layout change or an unconfirmed worktree baseline:

```text
??????? * (LOCAL:ok) ???: ???
```

The content matched the stored version, `track` was a no-op, `retrack` reported unrecorded changes and `align <PATH> --restore` cleared it. That exact combination was not reproduced in the current environment.

## Why it matters

- A user cannot tell whether the next step is `track`, `tree add`, `retrack` or `align --restore`.
- Contradictory answers from three commands make a clean tree look broken.

## Proposal

1. Use one dirty criterion for trees. Either compare the Layout's recorded structure with the scan, or update the baseline whenever the Layout entry changes. Then `status`, `track` and `retrack` agree.
2. Add a hint for the editing row, in both languages:

   ```text
   zh-CN: 工作树与记录版本不一致，可尝试 `rola align <路径> --restore`
   en: The worktree differs from the recorded version. Try `rola align <PATH> --restore`.
   ```

   Keep it separate from the pending-merge hint.

3. Document the `???????` placeholder in `status --help` or the book.

## Open questions

1. Which source is authoritative for a tree: the baseline or the Layout's recorded version?
2. Should the hint suggest `align --restore`, `tree add` or `track`? The answer depends on whether the worktree changed or the Layout changed.
3. Should the editing row keep the `???????` placeholder, or print the variant hash when one is known?

## Status

The missing explanation is confirmed from the code. The full state from the report still needs a focused reproduction before the dirty-check change is implemented.
