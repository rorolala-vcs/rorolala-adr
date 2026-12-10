给 Daemon 设计成权限矩阵

| 动作                        | 内部成员 (D: X) | 外部(D: X) | 黑名单 (D: X) | 白名单 (D: OK) | 管理员 (D: OK) |
| --------------------------- | --------------- | ---------- | ------------- | -------------- | -------------- |
| Fetch                       | OK              |            |               |                |                |
| Hold 其他人的条目           |                 |            |               |                |                |
| Hold 无主的条目             |                 |            |               |                |                |
| Hold 未持有的条目           | OK              |            |               |                |                |
| Give-up 其他人的条目        |                 |            |               |                |                |
| Give-up 无主的条目          |                 |            |               |                |                |
| Give-up 自己的条目          | OK              |            |               |                |                |
| Move 其他人的条目           | OK              |            |               |                |                |
| Move 无主的条目             | OK              |            |               |                |                |
| Move 自己的条目             | OK              |            |               |                |                |
| Soft Delete 其他人的条目    | OK              |            |               |                |                |
| Soft Delete 无主的条目      | OK              |            |               |                |                |
| Soft Delete 自己的条目      | OK              |            |               |                |                |
| Hard Delete 其他人的条目    |                 |            |               |                |                |
| Hard Delete 无主的条目      |                 |            |               |                |                |
| Hard Delete 自己的条目      | OK              |            |               |                |                |
| Sync Down 其他人的条目      | OK              |            |               |                |                |
| Sync Down 无主的条目        | OK              |            |               |                |                |
| Sync Down 自己的条目        | OK              |            |               |                |                |
| Sync Up 其他人的条目        |                 |            |               |                |                |
| Sync Up 无主的条目          |                 |            |               |                |                |
| Sync Up 自己的条目          | OK              |            |               |                |                |
| Sync Force Up 其他人的条目  |                 |            |               |                |                |
| Sync Force Up 无主的条目    |                 |            |               |                |                |
| Sync Force Up 自己的条目    | OK              |            |               |                |                |
| Create Entry (初次 Sync Up) | OK              |            |               |                |                |
|                             |                 |            |               |                |                |

> [!Note]
>
> 白名单 < 黑名单
> 黑白名单代表某一成员在此行为上的特例（像管理员一样操作 or 不允许操作）

可以用toml格式管理

```toml
# =============================================================
# Daemon 权限矩阵（Vault 级别）
# 存储位置：vault.toml → [vault_config.permission]
# 说明：
#   - default 表示该角色对该类动作的默认权限（true = 允许）
#   - 黑名单 / 白名单 表示针对某个成员在此行为上的特例覆盖
#   - 优先级：白名单 < 黑名单（黑名单优先，即黑名单可以否决白名单）
#   - 0.5 起刚引入 Daemon 协商，因此完全不向后兼容，旧格式不做迁移
# =============================================================

[vault_config.permission]

[vault_config.permission.roles.internal]          # 内部成员 (D: X)
fetch                = true
hold_others          = false
hold_unowned         = false
hold_unheld          = true
giveup_others        = false
giveup_unowned       = false
giveup_self          = true
move_others          = true
move_unowned         = true
move_self            = true
soft_delete_others   = true
soft_delete_unowned  = true
soft_delete_self     = true
hard_delete_others   = false
hard_delete_unowned  = false
hard_delete_self     = true
sync_down_others     = true
sync_down_unowned    = true
sync_down_self       = true
sync_up_others       = false
sync_up_unowned      = false
sync_up_self         = true
sync_force_up_others = false
sync_force_up_unowned= false
sync_force_up_self   = true
create_entry         = true

[vault_config.permission.roles.external]          # 外部成员 (D: X)
fetch                = false
hold_others          = false
hold_unowned         = false
hold_unheld          = false
giveup_others        = false
giveup_unowned       = false
giveup_self          = false
move_others          = false
move_unowned         = false
move_self            = false
soft_delete_others   = false
soft_delete_unowned  = false
soft_delete_self     = false
hard_delete_others   = false
hard_delete_unowned  = false
hard_delete_self     = false
sync_down_others     = false
sync_down_unowned    = false
sync_down_self       = false
sync_up_others       = false
sync_up_unowned      = false
sync_up_self         = false
sync_force_up_others = false
sync_force_up_unowned= false
sync_force_up_self   = false
create_entry         = false

[vault_config.permission.roles.blacklisted]       # 黑名单成员 (D: X)
fetch                = false
hold_others          = false
hold_unowned         = false
hold_unheld          = false
giveup_others        = false
giveup_unowned       = false
giveup_self          = false
move_others          = false
move_unowned         = false
move_self            = false
soft_delete_others   = false
soft_delete_unowned  = false
soft_delete_self     = false
hard_delete_others   = false
hard_delete_unowned  = false
hard_delete_self     = false
sync_down_others     = false
sync_down_unowned    = false
sync_down_self       = false
sync_up_others       = false
sync_up_unowned      = false
sync_up_self         = false
sync_force_up_others = false
sync_force_up_unowned= false
sync_force_up_self   = false
create_entry         = false

[vault_config.permission.roles.whitelisted]       # 白名单成员 (D: OK)
fetch                = true
hold_others          = true
hold_unowned         = true
hold_unheld          = true
giveup_others        = true
giveup_unowned       = true
giveup_self          = true
move_others          = true
move_unowned         = true
move_self            = true
soft_delete_others   = true
soft_delete_unowned  = true
soft_delete_self     = true
hard_delete_others   = true
hard_delete_unowned  = true
hard_delete_self     = true
sync_down_others     = true
sync_down_unowned    = true
sync_down_self       = true
sync_up_others       = true
sync_up_unowned      = true
sync_up_self         = true
sync_force_up_others = true
sync_force_up_unowned= true
sync_force_up_self   = true
create_entry         = true

[vault_config.permission.roles.admin]             # 管理员 (D: OK)
fetch                = true
hold_others          = true
hold_unowned         = true
hold_unheld          = true
giveup_others        = true
giveup_unowned       = true
giveup_self          = true
move_others          = true
move_unowned         = true
move_self            = true
soft_delete_others   = true
soft_delete_unowned  = true
soft_delete_self     = true
hard_delete_others   = true
hard_delete_unowned  = true
hard_delete_self     = true
sync_down_others     = true
sync_down_unowned    = true
sync_down_self       = true
sync_up_others       = true
sync_up_unowned      = true
sync_up_self         = true
sync_force_up_others = true
sync_force_up_unowned= true
sync_force_up_self   = true
create_entry         = true

# =============================================================
# 黑白名单特例覆盖（示例）
# 白名单 < 黑名单：若同一成员同时出现在两者中，以黑名单为准
# =============================================================

[vault_config.permission.overrides."user-1234"]          # 白名单成员：像管理员一样操作
type = "allow"
fetch                = true
hard_delete_others   = true
sync_force_up_others = true

[vault_config.permission.overrides."user-5678"]          # 黑名单成员：禁止一切操作
type = "deny"
fetch                = false
move_self            = false
create_entry         = false
```

0.5 刚引入 Daemon 协商，所以不做兼容性，这是留给以后的修改做兼容的，所以直接完全不兼容

修改所有 Daemon 的权限系统

权限是 Vault 级别的，存储在 vault.toml 中，是 [vault_config.permission] 的子参数
