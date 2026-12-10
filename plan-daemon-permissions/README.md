---
base-commit: 1fa47175
date: 2026-12-10
work-on: wip/daemon-permissions
---

# Daemon 权限矩阵

## Goal

After this change, every Daemon action is governed by a Vault-level permission matrix written under `vault.toml` at `[vault_config.permission]`. A member with a key is internal, a member without a key is external, and a keyless anonymous connection is accepted only when the machine sets `security.allow-anonymous-connection`. Read actions answer with `ActionError::Denied` and exit code 153 when the matrix refuses them. Write actions answer with a distinct `Denied` result beside the existing holder conflict results. A sync rewind (`--rewind-path` / `--rewind-all`) is gated by `sync_rewind_*` when the Vault write would move an entry back. The format is intentionally incompatible with `[auth] admins`, and no migration is written. A fresh session that reads only this file can carry out the work on `wip/daemon-permissions` without asking the user.

This file is local because `todo/` is gitignored. Add it with `git add -f todo/plan-daemon-permissions/README.md` only when the user asks to track the plan.

## Decisions

| Decision                   | Value                                                                                                                                | Why                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| Output of this round       | This plan only, no source edit and no build or test run                                                                              | The user asked to plan it                                                                     |
| Branch                     | `wip/daemon-permissions`                                                                                                             | Work branches off `main`                                                                      |
| Base commit                | `1fa47175`                                                                                                                           | Tree the plan was written against after #10                                                   |
| Configuration location     | `vault.toml`, `[vault_config.permission]`                                                                                            | The user set the Vault-level location                                                         |
| Compatibility              | No migration, `[auth] admins` stops granting anything                                                                                | 0.5 introduced Daemon negotiation, so the format breaks here                                  |
| Administrator list         | `permission.admins`                                                                                                                  | The user chose this exact key                                                                 |
| Name lists                 | `permission.whitelist` and `permission.blacklist` as arrays                                                                          | The user asked for two arrays under `permission`                                              |
| Overrides                  | `permission.overrides."<member>"` holds sparse per-action booleans and `type = "allow"                                               | "deny"`                                                                                       | The user kept per-action exceptions and asked that overrides carry only action booleans |
| Override resolution        | Explicit keys override the role. `type` supplies the default for keys the override omits                                             | This is the user's "overrides before roles" rule                                              |
| Role order                 | `admin`, then `blacklisted`, then `whitelisted`, then `internal`, then `external`                                                    | The user chose this order for keys no override writes                                         |
| Blacklist versus whitelist | A member in both takes the blacklisted role. An override written for that member still wins for its explicit keys                    | The blacklist vetoes the whitelist in role selection, while explicit exceptions stay explicit |
| Internal versus external   | A member found by key is internal. A member without a key is external                                                                | The user set this rule                                                                        |
| Anonymous role             | The reserved name `anonymous` is evaluated as `external`, and `overrides."anonymous"` may still change individual keys               | Anonymous is a keyless external connection, not a separate role table                         |
| Reserved name              | `anonymous` can never be registered as a real public key member                                                                      | The user chose the reserved name                                                              |
| Machine gate               | `security.allow-anonymous-connection` under the daemon preference, default `false`, with schema and generated headers                | The user set the machine gate and asked for schema work                                       |
| Client entrance            | Global `--anonymous` flag                                                                                                            | The user chose the flag                                                                       |
| Anonymous transport        | Still encrypted with an ephemeral signing key, no Vault member key is looked up                                                      | The user kept the handshake encrypted                                                         |
| Owner states               | `self`, `unowned`, and `other`                                                                                                       | The user corrected the three-state model                                                      |
| Hold mapping               | `hold_unowned = true`, `hold_self = true`, `hold_others = false` for internal                                                        | The user confirmed the old `hold_unheld` row was a documentation error                        |
| Read refusal               | `ActionError::Denied`, exit code 153, with fixed bilingual text                                                                      | The user chose read denied error                                                              |
| Write refusal              | New `Denied` result variants, separate from `Refused` and `HeldBy`                                                                   | The user chose write denied result                                                            |
| `fetch` coverage           | Every read-only action except the handshake and capability negotiation                                                               | The user chose all read-only actions                                                          |
| Sync owner lookup          | Permission is checked by the owner of the Layout entry behind the unit                                                               | The user chose Layout entry ownership                                                         |
| Rewind                     | `sync_rewind_*` gates `--rewind-path` and `--rewind-all`; the daemon checks it on a proven lower-version `set_remote`                | #10 renamed `--force-up`; no rewind flag crosses the wire                                     |
| Default permission         | A missing `[vault_config.permission]` denies every action for every role                                                             | No compatibility path is wanted, and a Vault with no administrator still starts by hand edit  |
| C ABI                      | Keep scalar accessors such as `admin_count` and `admin_at`, now reading `permission.admins`. Do not expose the override map across C | The opaque config handle carries ordinary data, and no complex map has a C shape              |

### Permission matrix

Write the following values into the role tables. `internal` uses the user's corrected owner mapping. `external` and `blacklisted` deny everything. `whitelisted` and `admin` allow everything.

```toml
[vault_config.permission]
admins = []
whitelist = []
blacklist = []

[vault_config.permission.roles.internal]
fetch = true
hold_others = false
hold_unowned = true
hold_self = true
giveup_others = false
giveup_unowned = false
giveup_self = true
move_others = true
move_unowned = true
move_self = true
soft_delete_others = true
soft_delete_unowned = true
soft_delete_self = true
hard_delete_others = false
hard_delete_unowned = false
hard_delete_self = true
sync_down_others = true
sync_down_unowned = true
sync_down_self = true
sync_up_others = false
sync_up_unowned = false
sync_up_self = true
sync_rewind_others = false
sync_rewind_unowned = false
sync_rewind_self = true
create_entry = true

[vault_config.permission.roles.external]
fetch = false
hold_others = false
hold_unowned = false
hold_self = false
giveup_others = false
giveup_unowned = false
giveup_self = false
move_others = false
move_unowned = false
move_self = false
soft_delete_others = false
soft_delete_unowned = false
soft_delete_self = false
hard_delete_others = false
hard_delete_unowned = false
hard_delete_self = false
sync_down_others = false
sync_down_unowned = false
sync_down_self = false
sync_up_others = false
sync_up_unowned = false
sync_up_self = false
sync_rewind_others = false
sync_rewind_unowned = false
sync_rewind_self = false
create_entry = false

[vault_config.permission.roles.blacklisted]
fetch = false
hold_others = false
hold_unowned = false
hold_self = false
giveup_others = false
giveup_unowned = false
giveup_self = false
move_others = false
move_unowned = false
move_self = false
soft_delete_others = false
soft_delete_unowned = false
soft_delete_self = false
hard_delete_others = false
hard_delete_unowned = false
hard_delete_self = false
sync_down_others = false
sync_down_unowned = false
sync_down_self = false
sync_up_others = false
sync_up_unowned = false
sync_up_self = false
sync_rewind_others = false
sync_rewind_unowned = false
sync_rewind_self = false
create_entry = false

[vault_config.permission.roles.whitelisted]
fetch = true
hold_others = true
hold_unowned = true
hold_self = true
giveup_others = true
giveup_unowned = true
giveup_self = true
move_others = true
move_unowned = true
move_self = true
soft_delete_others = true
soft_delete_unowned = true
soft_delete_self = true
hard_delete_others = true
hard_delete_unowned = true
hard_delete_self = true
sync_down_others = true
sync_down_unowned = true
sync_down_self = true
sync_up_others = true
sync_up_unowned = true
sync_up_self = true
sync_rewind_others = true
sync_rewind_unowned = true
sync_rewind_self = true
create_entry = true

[vault_config.permission.roles.admin]
fetch = true
hold_others = true
hold_unowned = true
hold_self = true
giveup_others = true
giveup_unowned = true
giveup_self = true
move_others = true
move_unowned = true
move_self = true
soft_delete_others = true
soft_delete_unowned = true
soft_delete_self = true
hard_delete_others = true
hard_delete_unowned = true
hard_delete_self = true
sync_down_others = true
sync_down_unowned = true
sync_down_self = true
sync_up_others = true
sync_up_unowned = true
sync_up_self = true
sync_rewind_others = true
sync_rewind_unowned = true
sync_rewind_self = true
create_entry = true

[vault_config.permission.overrides."user-1234"]
type = "allow"
fetch = true
hard_delete_others = true

[vault_config.permission.overrides."user-5678"]
type = "deny"
fetch = false
move_self = false
create_entry = false
```

### Read actions behind the `fetch` bit

The handshake and capability negotiation stay open. These ids are gated by `fetch`:

| ID  | Action               |
| --- | -------------------- |
| 6   | `ls-remote`          |
| 8   | `ls-remote-index`    |
| 9   | `read-remote-index`  |
| 10  | `fetch-layout`       |
| 17  | `bring-remote-index` |
| 18  | `fetch-ignore-rules` |

### Fixed user-facing text

Use these strings verbatim. Do not invent alternatives during implementation.

| Key                                               | en                                                                           | zh-CN                                    |
| ------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------- |
| `--anonymous` help                                | `Connect without naming a Vault member`                                      | `不指定保险库成员而建立连接`             |
| `security.allow-anonymous-connection` description | `Whether the daemon accepts connections that name no Vault member`           | `守护进程是否接受不指定保险库成员的连接` |
| `err_denied`                                      | `The Vault refused the action for this member`                               | `保险库拒绝了该成员执行此动作`           |
| `err_denied_help`                                 | `Ask the Vault administrator to change the Vault's permission configuration` | `请让保险库管理员修改保险库的权限配置`   |
| write `Denied` result                             | `The Vault refused this change for this member`                              | `保险库拒绝了该成员执行此更改`           |
| anonymous refused by machine                      | `This machine does not allow anonymous connections to its daemon`            | `本机不允许匿名连接到其守护进程`         |

## Steps

### S1. Define the permission config in the Vault crate

- **Files**: `modules/vault/src/permission.rs` new, `modules/vault/src/lib.rs`, `modules/vault/src/config.rs:34`, `modules/vault/src/config.rs:80`, `modules/vault/src/config.rs:115`, `modules/vault/src/config.rs:241`, `modules/vault/src/config.rs:295`
- **Change**: `Config` currently has `auth: AuthConfig` and `auth_config` accessors. Remove that field and `AuthConfig`. Add a `permission` field to `MetaConfig`, exposed under `[vault_config.permission]`. In the new module define `PermissionConfig`, `RolePermissions`, `Roles`, `OverrideKind`, `OwnerState`, and `PermissionAction` with all 26 keys from the matrix. Define `PermissionConfig::role_for(name, is_internal)` and `PermissionConfig::allows(name, is_internal, action, owner)`. `role_for` applies the order in Decisions and fills unset keys from the chosen role. `allows` applies the override for `name` last. `PermissionConfig::default()` denies every key for every role. Keep `Config::admin_count` and `admin_at` in the existing FFI impl, now reading `permission.admins()`. Add tests for full TOML round trips, deny defaults, blacklist over whitelist, explicit override over blacklist, and every 26-key name.
- **Verify**: `cargo test -p rorolala-vault`

### S2. Move every administrator reader and writer onto `permission.admins`

- **Files**: `app/cli/rola/src/vault/cmd_vault_admin.rs:3`, `app/cli/rola/src/vault/cmd_vault_admin.rs:75`, `app/cli/rola/src/vault/cmd_vault_admin.rs:168`, `app/cli/rola/src/vault/cmd_vault_admin.rs:258`, `app/cli/rola/src/vault/cmd_vault_admin.rs:266`, `app/cli/rola/src/vault/cmd_vault_admin.rs:290`, `app/cli/rola/i18n/error/vault.yml:27`, `app/cli/rola/i18n/error/vault.yml:29`, `app/cli/rola/i18n/error/vault.yml:53`, `app/cli/rola/i18n/error/vault.yml:55`, `modules/daemon/src/actions/layout_remote.rs:738`, `modules/daemon/src/begin.rs:870`, `modules/daemon/src/begin_tests.rs:732`
- **Change**: Replace `auth_config()` and `auth_config_mut()` with `permission_config()` and `permission_config_mut()`, then `admins()`, `add_admin()`, and `remove_admin()` on that value. Change the two error strings that tell a reader to edit `[auth] admins` so they name `[vault_config.permission] admins`. Keep the "write the first administrator by hand" behavior, since a deny-all Vault has no administrator to promote the first one. Change the `RegisterAdmin` guard to read the new list. Update the test fixture that writes `[auth]` so it writes `[vault_config.permission]` instead.
- **Verify**: `cargo check -p rola -p rorolala-daemon` and `cargo ci i18n`

### S3. Add the read denial error and carry it over the preamble

- **Files**: `modules/protocol/src/error.rs:21`, `modules/protocol/src/error.rs:102`, `modules/protocol/src/error.rs:144`, `modules/protocol/src/error.rs:176`, `modules/daemon/src/wire.rs:42`, `modules/daemon/src/wire.rs:65`, `modules/daemon/src/wire.rs:73`, `modules/daemon/src/action.rs:273`, `modules/daemon/src/begin.rs:795`, `modules/daemon/src/begin_tests.rs`, `app/cli/rola/src/error/action.rs`, `app/cli/rola/src/exit_codes.rs:297`, `app/cli/rola/i18n/error/action.yml`, `app/cli/rola/i18n/exit_codes.yml`
- **Change**: Add `ActionError::Denied` with no payload. Its `Display` says `the Vault refused the action for this member`, and `Failure::name` returns `action_error_denied`. In `wire.rs`, add a denial marker of `[0xFF, 0xFF]` and change the preamble answer to a `Confirmation` enum with `Id([u8; 2])` and `Denied`. Keep `confirmation` and add `denial`. On the Vault, write the denial marker instead of the id when a gate refuses the action. On the Workspace, map `Confirmation::Denied` to `ActionError::Denied`. Add `EC_ERR_ACTION_DENIED = 153` with its `exit_codes.denied` doc key, import it in `action.rs`, and add the fixed i18n text. Add `action_denied` to `exit_codes.yml`. Regenerate `src/exit_codes/explain.rs` through the project's generator and commit it, never hand edit it. Update preamble tests for both answers.
- **Verify**: `cargo test -p rorolala-protocol -p rorolala-daemon` and `cargo ci i18n`

### S4. Add anonymous identity, random key generation, and the machine switch

- **Files**: `Cargo.toml`, `modules/auth/Cargo.toml`, `modules/auth/src/key.rs`, `modules/auth/src/member.rs:21`, `modules/auth/src/lib.rs`, `modules/daemon/src/preference.rs:397`, `modules/daemon/src/preference.rs:415`, `modules/daemon/src/preference_schema.rs`, `modules/daemon/src/begin.rs:744`, `modules/daemon/src/begin.rs:788`, `modules/daemon/src/begin.rs:790`, `modules/daemon/src/begin.rs:810`, `modules/daemon/src/begin.rs:849`, `app/daemon-win/src/preferences.generated.h`, `app/daemon-linux/src/preferences.generated.h`
- **Change**: Declare `getrandom` 0.3.4 in `[workspace.dependencies]` and use it in `modules/auth`. Add `SigningKey::random()` for an ephemeral Ed25519 key. Add `ANONYMOUS_MEMBER_NAME`, `Member::anonymous()`, and `Member::is_anonymous()` in `modules/auth/src/member.rs`. An anonymous member carries no key path, so `get_key()` stays an error and callers use `is_anonymous()` before reading it. Add `allow_anonymous_connection` to `Security`, default `false`, with the fixed schema description, then regenerate `preference_schema.rs` and both generated headers through `dev/daemon-schema`. In `serve`, when `request.account == "anonymous"`, require the preference from the active `Resolution`, build `Member::anonymous()`, skip `member_for` and the peer key equality check, and keep the encrypted channel. Refuse `anonymous` in `member_for` before any registration path, so a public key file under that name is never admitted as a real member. Add tests for refusal by default, acceptance when enabled, and refusal to register the reserved name.
- **Verify**: `cargo test -p rorolala-auth -p rorolala-daemon` and `cargo ci generated`

### S5. Add `--anonymous` and an action identity

- **Files**: `app/cli/setups/src/anonymous_flag.rs` new, `app/cli/setups/src/lib.rs:70`, `app/cli/rola/src/account.rs:24`, `app/cli/rola/src/keys.rs:56`, `modules/protocol/src/identity.rs` new, `modules/protocol/src/lib.rs`, `modules/protocol/src/context.rs`, `modules/daemon/src/action.rs:55`, `modules/daemon/src/action.rs:146`, `modules/daemon/src/action.rs:263`, `app/cli/rola/src/cmd_*.rs` files that call `account_named` or `proc_action*`
- **Change**: Copy the shape of `OfflineFlagSetup` into `AnonymousFlagSetup` with `ResAnonymous` and the `--anonymous` flag, then register it after `OfflineFlagSetup`. Add `ActionIdentity::{Named(Account), Anonymous(SigningKey)}` in `modules/protocol`, with `name()`, `signing_key()`, `peer_key()`, and `is_anonymous()`. Keep `ActionContext::new_workspace_ctx` for named calls and add `new_anonymous_ctx(name)` so an anonymous Workspace context carries the reserved name but no local `Account`. Change `proc_action`, `proc_action_by`, `proc_action_with_stores`, and `exchange` to take `&ActionIdentity`, and make `wire::Request.account` read `identity.name()`. Add `identity_named` in `rola` that returns `ActionIdentity::Named` from `account_named`, and `identity_anonymous` that returns `ActionIdentity::Anonymous(SigningKey::random())`. Update every command found by `git grep -n -e 'account_named' -e 'proc_action' -- ':(glob)app/cli/rola/src/**/*.rs'` to use the matching identity helper. Commands that only need a key for local signing still use the named account path.
- **Verify**: `cargo check -p rola -p rorolala-daemon` and `cargo ci i18n`

### S6. Gate all read-only actions with `fetch`

- **Files**: `modules/daemon/src/permission.rs` new, `modules/daemon/src/begin.rs:788`, `modules/daemon/src/actions/fetch_layout.rs`, `modules/daemon/src/actions/fetch_ignore_rules.rs`, `modules/daemon/src/actions/list_remote.rs`, `modules/daemon/src/actions/list_remote_index.rs`, `modules/daemon/src/actions/read_remote_index.rs`, `modules/daemon/src/actions/bring_remote_index.rs`
- **Change**: Add `gate_read_action(ctx, id)` in the daemon. It reads the Vault-side member name and config, skips ids 0 and 21, maps the six ids listed above to `fetch`, and writes a denial marker when `allows` is false. Call it in `serve` after the Vault is resolved and after the member is established, before the confirmation frame. The gate runs once per action rather than in each read action, so a later read action cannot forget it. Add one test per gated id with a deny-all config and one test that handshake and capabilities still confirm.
- **Verify**: `cargo test -p rorolala-daemon`

### S7. Add owner classification and `Denied` results to Layout writes

- **Files**: `modules/daemon/src/actions/layout_remote.rs:53`, `modules/daemon/src/actions/layout_remote.rs:460`, `modules/daemon/src/actions/layout_remote.rs:489`, `modules/daemon/src/actions/layout_remote.rs:516`, `modules/daemon/src/actions/layout_remote.rs:542`, `modules/daemon/src/actions/layout_remote.rs:643`, `modules/daemon/src/actions/layout_remote.rs:691`, `modules/daemon/src/actions/layout_remote.rs:713`, `modules/daemon/src/actions/layout_remote.rs:780`, `modules/daemon/src/actions/layout_remote.rs:830`, `modules/daemon/src/actions/request_ownership.rs`, `modules/daemon/src/actions/giveup_ownership.rs`, `modules/daemon/src/actions/move_remote_path.rs`, `modules/daemon/src/actions/create_remote_entry.rs`, `modules/daemon/src/actions/set_remote_version.rs`, `modules/daemon/src/actions/write_remote_entries.rs`, `modules/daemon/src/actions/remove_remote_path.rs`, `app/cli/rola/src/layout/cmd_layout_path.rs:417`, `app/cli/rola/src/layout/cmd_layout_path.rs:464`, `app/cli/rola/src/layout/cmd_layout_path.rs:710`
- **Change**: Add `OwnerState::of(owner, me)` in `layout_remote.rs`. Replace the `admin: bool` argument of `remote_write` and `remote_transact` with `&PermissionConfig`. In `take` and `giveup`, classify the entry owner and check `hold_*` and `giveup_*` before any holder conflict check. In `move_remote`, accept a permission predicate from the caller. `move-remote-path` uses `move_*` for ordinary moves and `soft_delete_*` when the destination starts with `@/removed/`. In `create_remote` and `set_remote`, check `create_entry` and `sync_up_*` respectively; `set_remote` checks `sync_rewind_*` instead when the write is a proven lower version, see S8. In `remove_remote`, check `hard_delete_*`. Add `Denied` to `Ownership`, `OwnershipKind`, `PathMove`, `PathMoveKind`, `EntryWrite`, its exported kind, `EntryRemove`, and `RemoveKind`, then update every conversion and exhaustive match. Keep `Refused` and `HeldBy` for the cases where permission was granted but another member holds the entry. In `rola`, map each new `Denied` result to one `ErrorPermissionDenied` type using the fixed write text and exit code 153.
- **Verify**: `cargo test -p rorolala-daemon`, `cargo test -p rola`, and `cargo ci integration-test`

### S8. Gate sync directions and rewinds by Layout entry owner

- **Files**: `modules/daemon/src/actions/sync_storage.rs:363`, `modules/daemon/src/actions/sync_storage.rs:444`, `modules/daemon/src/actions/sync_all.rs:75`, `modules/daemon/src/actions/sync_hashes.rs:69`, `modules/daemon/src/actions/sync_index.rs:77`, `modules/daemon/src/actions/sync_tree.rs:70`, `modules/daemon/src/actions/layout_remote.rs:830`, `modules/layout/src/layout.rs:544`
- **Change**: Add `owner_for_key(ctx, key)` in the daemon. It reads the Vault Layout through `Layout::entries()`, matches the entry whose version digest equals the storage key, and answers `OwnerState` with `unowned` when no entry resolves the key. In `carry_direction`, before a unit moves in either direction, the Vault side checks `sync_down_*` for down and `sync_up_*` for up using that owner state. If the check fails, stop with `ActionError::Denied` before the sender writes the unit. Apply the same check where `sync-index-all` and `sync-tree` choose their up and down key sets. In `set_remote`, before the holder check, read the Vault's current entry and the incoming version; if the incoming version is a proven ancestor of the Vault's current version, check `sync_rewind_*`, otherwise `sync_up_*`. The proof walks the Vault's index at `INDEX_DIR` with `VCSIndex`, the way `Relations::descends` does (`src/write/sync.rs:632-658`). No rewind flag crosses the wire: `--rewind-path` and `--rewind-all` are client-side directions that produce a `set_remote` with a lower version. A write that is not proven below uses `sync_up_*` and is not a rewind. `--rewind-all` never writes an entry this account does not hold; it receives it as it would without the flag. The `sync_rewind_*` keys are now used.
- **Verify**: `cargo test -p rorolala-daemon` and `cargo ci integration-test`; tests for a proven lower version allowed by `sync_rewind_self`, denied by `sync_rewind_self = false`, and a normal up still checked by `sync_up_*`

### S9. Update documentation, changelog, and translations

- **Files**: `book/app/daemon/actions.md:81`, `book/concepts/account-and-key.md:48`, `book/concepts/vault.md:43`, `book/concepts/ownership.md`, `dev/CHANGELOG-DETAILS.md:5`, `app/cli/rola/i18n/error/action.yml`, `app/cli/rola/i18n/error/layout.yml`, `app/cli/rola/i18n/error/vault.yml`, `app/cli/rola/i18n/exit_codes.yml`, `app/cli/rola/i18n/cmd_global.yml` where global flag help is stated
- **Change**: Replace the "Who may ask" table in `book/app/daemon/actions.md` with the matrix rules, including the `fetch` gate, the `sync_rewind_*` gate, and the `--rewind-path` / `--rewind-all` direction. Change the Vault concept pages so `[vault_config.permission]` replaces `[auth]`. Add one `feature` entry to 0.5.0 in `dev/CHANGELOG-DETAILS.md`, marked breaking, saying that the permission format is incompatible and old `[auth] admins` grants nothing. Add the fixed strings from Decisions to the named i18n files, with `err_denied` and `err_denied_help` under `error.action`, `err_denied` under `error.layout`, and the 153 explanation under `exit_codes`. Add help for `--anonymous` to the global flag help file. Run the symbol checker on this plan and every i18n file changed.
- **Verify**: `python .agents/skills/write-documents/scripts/check_symbols.py todo/plan-daemon-permissions/README.md app/cli/rola/i18n/error/action.yml app/cli/rola/i18n/error/layout.yml app/cli/rola/i18n/error/vault.yml app/cli/rola/i18n/exit_codes.yml` and `cargo ci i18n`

### S10. Run the full gate

- **Files**: all files above
- **Change**: No source change in this step. Run the checks in order, fix any failure in its owning step, and rerun the affected step before rerunning the full gate.
- **Verify**: `cargo fmt --all -- --check`, `cargo ci i18n`, `cargo ci generated`, `cargo test -p rorolala-vault -p rorolala-auth -p rorolala-protocol -p rorolala-daemon -p rola`, `cargo ci integration-test`, `cargo ci check`

## Verification

`cargo ci check` reaches these checks for this change, in this order.

1. `fmt`, because every crate above has edited Rust source.
2. `i18n`, because action, layout, vault, exit code, and global flag strings change.
3. `generated`, because `preference_schema.rs` and both desktop headers are regenerated and `exit_codes/explain.rs` is regenerated from new constants.
4. `test`, because config, protocol, auth, and daemon behavior change.
5. `integration-test`, because `rola` and the Daemon are exercised as programs and the C ABI result enums gain variants.

`dotnet-lint` and `dotnet-integration-test` do not apply because no C# source changes. The C++ header check does not apply because no C++ source changes, while the C suite does apply because exported Rust enums change. The C suite is skipped on Windows and musl targets by the integration runner, so run it on a POSIX build with a C toolchain before calling the change done.

## Out of scope

- No change to the rewind mechanism implemented by #10. `--rewind-path`, `--rewind-all` and `Kind::Rewind` are already in the tree; this plan only gates the Vault write.
- No rewind flag in the C ABI or the sync request. The daemon infers a rewind from a proven lower version.
- No migration or compatibility reader for `[auth] admins`.
- No new action ids and no API version bump for the existing action APIs.
- No change to the handshake or capability negotiation being open.
- No Desktop UI code beyond regenerated preference headers.
- No change to how a named member's key is discovered.
- No change to the binary Layout format, store format, or index format.

## Revisions

| Date       | Base     | What changed                                                                                                                                                            |
| ---------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-10 | aead5a7  | Initial plan from the user's decisions                                                                                                                                  |
| 2026-12-11 | 1fa47175 | `--force-up` resolved by #10 as `--rewind-path` / `--rewind-all`; keys renamed to `sync_rewind_*`; S8 gates a proven lower-version `set_remote`; open question cleared. |

## Open questions
