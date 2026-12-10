# retrack: resolve a bare Uuid through local tree refs

## Summary

After a root tree is forked, the old `Uuid` can still be named by a local ref but no longer appears in the Layout. `rola retrack . <OLD-UUID>` then fails with "no Layout here or upstream holds the entry", while `rola retrack . <REF-NAME>` succeeds. The parser treats a bare `Uuid` as an entry and looks only in the Layouts, never in the ref table.

## Reproduction

```sh
rola retrack . <old-version>
rola retrack . --fork --set-name old-v1
rola retrack . b189ea01-3364-4605-9951-4ca2c15f5190
```

Observed:

```text
Error: No Layout here or upstream holds the entry `b189ea01-3364-4605-9951-4ca2c15f5190`
Help: Fetch the Vault's Layout with `rola fetch`, or give the file a new Uuid with `--fork`
```

The same run with the ref name succeeds:

```sh
rola retrack . v1
```

## Root cause

`src/write/retrack.rs::recording_of` reads the target in this order (`src/write/retrack.rs:3140-3203`):

1. An exact local ref name.
2. A step count and a version number.
3. A `Uuid`.
4. A hash.
5. A path of the Vault's Layout.

A ref name becomes `EntryTarget::Ref` and `ref_entry` can fall back to `tree_ref.cached` when no Layout records the `Uuid` (`src/write/retrack.rs:2846-2895`). A bare `Uuid` becomes `EntryTarget::Uuid`, and `recorded_entry` looks only in the local Layout and the fetched Vault Layout (`src/write/retrack.rs:1851-1863`). It never consults the refs.

The error is rendered by `retrack.err_entry_unknown_uuid` (`app/cli/rola/i18n/cmd_retrack.yml:262-268`).

## Why it matters

- The old `Uuid` and its cached version are known locally in a ref, but the raw `Uuid` is refused.
- The help suggests `--fork`, even though the user already has the identity in a ref and does not want another one.
- Two spellings of the same target now behave differently, which is hard to explain in a script.

## Proposal

Choose one of these shapes:

- Resolve a `Uuid` that is not in any Layout through the local refs. If a ref names it, use the ref's cached version, the same fallback `EntryTarget::Ref` already uses.
- Keep the refusal, but change `retrack.err_entry_unknown_uuid_help` to mention `rola tree refs` and the ref name, since that is the working spelling.

The first option changes target resolution and needs an interface decision. The second is a small error-message change.

## Open questions

1. Should a bare `Uuid` that a ref names be accepted, or should the user be required to name the ref?
2. If it is accepted, which version does it record: the ref's cached version, or a Layout entry if the `Uuid` appears there later?
3. Does this resolution belong in `retrack` only, or in every command that takes a `Uuid`?

## Status

Confirmed from the code path. The commands were not run because `retrack` writes the Layout and the worktree.
