# tree: make local ref scope and pending-name semantics visible

## Summary

`rola tree refs` and the `refs` array in `rola status --json` are easy to misread. A local ref names a tree `Uuid`, not a version, and its cached version follows the entry. `tree refs` always lists workspace-level refs, even when run inside a subtree. The pending `current` name disappears from the list once a ref or an upstream entry names the root. In JSON, `current: false` means "this is not the pending `current` name", not "this is not the head version".

## Current behaviour

- `src/tree_refs.rs:1-12` defines a ref as a name for a tree `Uuid`. The object written beside the name is the version the `Uuid` recorded when the ref was last written or aligned.
- `track` updates every ref that names the entry through `tree_refs::update_cached_version` (`src/write/track.rs:2376`). The ref therefore follows the tree's new version.
- `tree set-refs <NAME> <TARGET>` writes `refs/<NAME>`. A ref with the same name is replaced. Different names can point at the same `Uuid` (`src/tree_refs.rs:344-362`).
- `tree refs` reads `refs` under the workspace root only (`app/cli/rola/src/tree/cmd_tree_refs.rs:105-109`). It does not scope the list to the current directory.
- `current` is listed only while no ref and no upstream entry names the root (`app/cli/rola/src/tree/cmd_tree_refs.rs:115-135`). The file itself is not deleted, because it is no longer needed rather than wrong (`src/tree_refs.rs:189-199`).
- `StatusRef.current` means "this is the pending `current` name rather than a ref" (`app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:496-505`).

## Reproduction

From a subtree of `omg-ws`, `tree refs` still lists the workspace-level ref:

```sh
cd fine
rola tree refs
```

```text
name  UUID      version
main  b08e4908  44aa2fd
```

The workspace has both a `current` file and a ref:

```text
.rola/info/tree/current: omg
.rola/info/tree/refs/main: b08e4908-a8c8-4c93-b9b9-7885022261bf blake3:44aa2fd...
```

`tree refs` shows only `main`. In `status main --json`, `main` points at the highest version but reports `current: false`:

```json
"refs": [
  {
    "name": "main",
    "version": "44aa2fd6bdf1565a11d6a61bceadd0b860e6b60f1727f950861ee5bff8bf8862",
    "current": false
  }
]
```

## Why it matters

- A ref looks like a version tag, so a reader expects `set-refs` to pin a version. It pins a tree identity, and the cached version moves on the next `track`.
- A ref listed inside a subtree has no scope label, so it looks like a ref of the subtree.
- A hidden `current` name looks deleted, and `current: false` looks like "not the head".
- The report's observation that one UUID has one name is only true between `current` and a ref. Two refs can name one `Uuid` today.

## Proposal

- Document the model in `tree set-refs` help and the book: a ref names a tree `Uuid`, its cached version follows `track`, a same-name ref is moved, and different names may coexist.
- Add a scope line or column to `tree refs`, for example "local names of workspace root trees". Decide whether the command should be hidden or scoped inside a subtree.
- Show `current` as a row with a `pending` or `stale` state, or document why it is hidden once a ref names the root.
- Rename `refs[].current` to `pending_current` or `is_pending_name`, or document the current meaning in the JSON reference.

## Open questions

1. Should `tree refs` list every workspace ref with a scope column, or only the refs that name the current tree?
2. Should `current` stay hidden once a ref names the root, or be shown as a pending name until it is cleared?
3. Is the JSON field rename acceptable as a breaking change, or should the docs keep the current name?
4. Is it intended that two refs can name one `Uuid`, or should `set-refs` remove other names for the same tree?

## Status

Confirmed against `17d3108e` with read-only runs in `D:\rorolala-test\omg-ws`. The documentation and display changes are not implemented.
