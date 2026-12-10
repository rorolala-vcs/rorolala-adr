# vcs-index: JSON listing omits each version's hash

## Summary

`rola vcs-index ls-versions` prints a version hash in the human table, but `--json` returns each record without it. Scripts cannot map a variant back to its version.

## Reproduction

```sh
rola vcs-index ls-versions --json-pretty
```

Observed record:

```json
{
  "version_num": 1,
  "version": {
    "variant": "21e2d96792ab0732fe3169ff3d5a91ba0f49d94c47781a30109064d6da6daaaf"
  },
  "variant": {
    "storage_hash": "df6f3f6ee69db2fa40cc723ce5684fad7c2460b62c43ca906f0ca6bad8128ccc",
    "base_version": "ccba363c3f576d7fae74519f47a82d275e225dbd809d1d3a0b80f391a607a219",
    "join": null,
    "creator": "1b26135e0951d9b76b54e7f7cade7a34cbb2acf539582389d9089eab91e92ad6",
    "message": "c2e22749f49e0f493a191b88b9fb803d0f7a21d854b543cba347efa97f7ad2c7"
  }
}
```

The human table has the hash:

```text
number  version  variant
1       b3c6af6  21e2d96
```

## Root cause

`app/cli/rola/src/vcs_index/cmd_vcs_index_ls_versions.rs:90-115` builds a `published` value with `"hash": key.hex()` for the template path. The `--json` path calls `render_each!(&versions)` and serializes `ItemVersion` instead.

`ItemVersion` (`app/cli/rola/src/vcs_index/cmd_vcs_index_ls_versions.rs:128-137`) has only `version_num`, `version` and `variant`. `Version` serializes only `variant`: `version_num` is skipped by serde, and the version's own hash is the index key rather than a field (`modules/vcs/src/version.rs:22-34`).

## Why it matters

- A script has to parse the human table or guess the version from the variant.
- `rola status --json` already provides `version_hashes`, so the two listing commands disagree on their JSON shape.
- The missing hash makes the R1 display defect harder to diagnose from JSON.

## Proposal

Add the version hash to `ItemVersion` and set it from `key.hex()` when the item is built. The field name needs an interface decision. The existing template path already uses `"hash"`, so it is the consistent choice:

```json
{
  "hash": "b3c6af63bcd41e0ebb49ae0a1d6b8df9b17c8b7c94d1d2fbade3fcc2519b313c",
  "version_num": 1,
  "version": { "variant": "..." },
  "variant": { "...": "..." }
}
```

The human renderer can use the same field instead of calling `item.version.hash().hex()`. Do not add the field only to `published`, because `--json` does not read it.

## Open questions

1. Should the field be `hash` or `version_hash`?
2. Should the record keep the nested `version` object, or flatten `version_num` and `version_hash` onto the record?

## Status

Confirmed against `17d3108e` with a read-only run in `D:\rorolala-test\omg-ws`.
