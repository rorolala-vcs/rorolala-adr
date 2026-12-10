# tree: show a directory's node key in ls-tree

## Summary

`rola tree ls-tree` prints `040000 tree -` for every directory. The human table and `--json` both use `-`. A directory in a tree does have a node key, but the `TreeStructure` projection does not keep it.

## Reproduction

```sh
rola tree ls-tree 44aa2fd
```

Observed:

```text
040000 tree -  .agents
040000 tree -  .agents/skills
040000 tree -  .agents/skills/changelog-entry
100644 blob 02e4c08  .agents/skills/changelog-entry/SKILL.md
040000 tree -  .cargo
100644 blob b16a4ef  .cargo/config.toml
```

`--json` returns `"storage": "-"` for each directory.

## Why it matters

- Users coming from `git ls-tree` expect a tree object hash and cannot compare the directory with the underlying `RLTN` node.
- Debugging a tree structure needs a second reader for the nodes, so `ls-tree` answers only half of its name.

## Root cause

`TreeEntry` stores `path`, `kind`, `mode`, `storage` and `target`. A directory is built with no `storage` (`modules/tree/src/structure.rs:78-114`).

`TreeReader::structure` walks the nodes, expands them into path entries and discards each directory's own node key (`modules/tree/src/node.rs:514-533`). The listing then hardcodes `-` for `EntryKind::Directory` in `app/cli/rola/src/tree/cmd_tree_ls_tree.rs:240-305`.

## Proposal

Decide what `ls-tree` should answer:

- Keep the structure projection. A directory has no content hash in this model, so `-` is accurate. Document that in the command help instead of treating it as a missing value.
- Add the directory node key to `TreeEntry`. This affects construction, serialization and every consumer of `TreeStructure`.
- Add a node-level listing mode that reads the `RLTN` nodes directly. This leaves `TreeStructure` unchanged and keeps the current listing for scripts that depend on it.

The third option has the smallest effect on existing data. The first option has the smallest code change.

## Acceptance criteria

- The chosen output is documented and covered by a test.
- The human table and `--json` agree.
- A directory row either names a key with a defined meaning, or states why it has none.

## Open questions

1. Is `-` a deliberate Git-compatible placeholder, or was the key simply not available?
2. Should the displayed value be the node key or a derived tree hash?
3. Does any script already depend on `"storage": "-"`?

## Status

Confirmed against `17d3108e`. This is a design choice, not a regression.
