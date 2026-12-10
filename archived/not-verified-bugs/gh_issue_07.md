# status: describe a tree entry without calling it a file

## Summary

`rola status <TREE>` reuses the file wording for a tree entry. When nobody holds the tree, the line says "The file is held by nobody" in English and uses the same file noun in Chinese. The same string is correct for a file, so the tree case is the wrong one.

## Reproduction

```sh
rola status fine/tree-toy
```

Observed for an unheld tree:

```text
The file is held by nobody
```

The held case has the same problem:

```text
The file is held by `alice`
```

## Root cause

`app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:699-705` builds the clause from `Standing.holder` alone:

```rust
standing.holder.as_ref().map_or_else(
    || t!("status.holder_nobody").trim().to_owned(),
    |holder| t!("status.holder_held", holder = holder).trim().to_owned(),
)
```

`Standing` has no entry kind (`app/cli/rola/src/vcs_index/cmd_vcs_index_lookback.rs:407-428`). The i18n keys `status.holder_held` and `status.holder_nobody` hardcode the word "file" in both languages (`app/cli/rola/i18n/cmd_status.yml:59-65`).

## Why it matters

A tree is one Layout entry, not a file inside the tree. The current line makes the user look for a file the message is not about.

## Proposal

Change the two strings to a neutral noun, for example "The entry is held by nobody" and "The entry is held by `%{holder}`". This covers files and trees without carrying the kind through the ABI.

If the wording should distinguish the two, add the entry kind to `Standing` and choose "file" or "tree" at render time. That changes the `status --json` shape and needs an interface decision.

## Open questions

1. Is a neutral "entry" acceptable for files, or should the text say "file" or "tree" explicitly?
2. Does the Desktop copy need the same change? `app/desktop/Plugins/RorolalaVCSPlugin/i18n/rorolala_vcs/strings.yml` has its own copy of the string.

## Status

Confirmed from the code path. The unheld tree case was not reproduced in the current workspace.
