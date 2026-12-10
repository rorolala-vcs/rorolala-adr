# status: version rows are labelled with the base version hash

## Summary

`rola status <PATH>` and `rola vcs-index lookback` draw one row per variant, but the version hash printed on a row is the hash of the version the variant is based on, not the version it produced. On a linear chain the top row therefore shows the previous version's hash, and the two oldest rows show version 0's hash. The `--json` result reports the correct `version_hashes`.

## Reproduction

On a tree with two versions:

```sh
rola status .
```

Observed:

```text
d2376f9 o (LOCAL:tree-toy) catilgrass: tree v2
d2376f9 o catilgrass: tree v1
```

`rola status . --json-pretty` reports the two versions correctly:

```json
"version_hashes": {
  "0": "d2376f9c2df120c452b1919c2431f3ec216df393942014cee0813806ef8e7549",
  "1": "b5cb5a6de587118102e993d412cd3a66a3441a5764ab2415d8458319936cb30c"
}
```

Both rows print version 0's hash. On a seven-version tree the same shift appears: the row for version 6 prints version 5's hash, and the rows for versions 1 and 0 both print version 0's hash.

## Root cause

`LevelView.number` in `modules/vcs/src/lookback.rs` is the number of the version the level is based on. `gather` assigns it with `top - 1 - at` (`modules/vcs/src/lookback.rs:381`), and `modules/status/src/graph.rs::versions_of` uses `level.number + 1` for the version the level produced (`modules/status/src/graph.rs:229-234`).

`app/cli/rola/src/graph.rs::rows` uses `level.number` as if it were the produced version:

- `app/cli/rola/src/graph.rs:177-201` looks up `version_hashes[level.number]` for both the spine variant and the variants merged beside it.
- `app/cli/rola/src/graph.rs:196` inserts the origin row at `number + 1`, which shows the intended base-version meaning.
- `app/cli/rola/src/graph.rs:207-214` labels `first` with version 0, which is correct.

The doc comment on `LevelView.number` says "The number of the version this level stands for" (`modules/vcs/src/lookback.rs:56`), while `Node.level` says "the number of the version it is based on" (`modules/vcs/src/graph.rs:75`). The two disagree.

## Why it matters

- Copying the hash from the top row into `rola retrack` moves the record to the previous version, not the current one.
- A two-version tree cannot be read at all because both rows carry the same hash.
- `--json` and the Desktop `VersionGraph` are correct, so only the terminal drawing is wrong.

## Proposal

Pick one meaning for `LevelView.number` and make every reader agree. Keeping the current base-version meaning is the smaller change:

- Use `version_hashes[level.number + 1]` for the spine row and keep `version_hashes[0]` for `first`.
- For a merged variant, decide whether the row should name the base version (`level.number`) or the variant. A merged variant did not produce a version in this chain, so the base version or the variant hash are the two defensible choices.
- Fix the `LevelView.number` doc comment, or rename the field to `base`.
- Fix the `chain()` test helper in `app/cli/rola/src/graph.rs:1130-1135`, which currently maps `level.number` directly to a version hash and therefore encodes the bug. Add a test built from a real `Lookback` that asserts the top row equals `version_hashes[top]`.

## Open questions

1. Should a merged variant row show the base version hash, the variant hash, or `???????`?
2. Does any external reader depend on `levels[].number` in `vcs-index lookback --json`? Renaming it would be a breaking change.

## Status

Confirmed against `17d3108e` with a read-only run in `D:\rorolala-test\omg-ws`. The proposed fix is not implemented.
