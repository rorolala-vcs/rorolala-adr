# cut: default result omits the new UUID

## Summary

`rola cut` gives the entry a fresh `Uuid` by default, but the default result line only reports the new version hash. The new UUID is printed only with `--keep-uuid`, even though `CutOutcome` carries it in both cases.

## Reproduction

```sh
rola fs-ops cp fine/ok fine/legacy
rola cut fine/legacy <target-version> --offline
```

Observed with the default message:

```text
Cut `fine/legacy` at `V1 (e45161b)`: the new file records `ab10b531`, 2 versions kept
```

`ab10b531` is the new version hash. The new UUID, `0dfdbe05-3094-497a-a42c-a67f1c643e96` in the report, needs a second `rola entries` run to see.

With `--keep-uuid` the UUID is printed:

```text
Cut `fine/legacy` at `V1 (e45161b)`: `e9612605-fd7e-4517-8a19-54088fdfdb95` now records `91372df0`, 1 version kept, forked from the Vault
```

## Root cause

`app/cli/rola/src/cmd_cut.rs:316-333` selects between `cut.result_kept_uuid` and `cut.result`. The default form is passed `file`, `point`, `to` and `count`. `uuid` is passed only to the kept form.

`CutOutcome` already has both values (`src/write/cut.rs:42-55`):

- `to`: the version the entry records after the cut, as hex.
- `uuid`: the `Uuid` the path records after the cut.

## Why it matters

A cut changes file identity. The new UUID is the primary result, and a script should not need a second command or a parse of the human output to learn it.

## Proposal

Add `uuid` to the default `cut.result` message and name both values explicitly:

```text
Cut `fine/legacy` at `V1 (e45161b)`: new UUID `0dfdbe05-...`, version `ab10b531`, 2 versions kept
```

Update `app/cli/rola/i18n/cmd_cut.yml` in both languages. Keep the "forked from the Vault" clause in `cut.result_kept_uuid`.

## Open questions

1. Should the default and `--keep-uuid` forms share one message with an optional fork clause, or stay separate?
2. Is "the new file records" the intended name for the version? It currently reads as if it were the UUID.

## Status

Confirmed from the code path. The command was not run because it writes the Layout and the worktree.
