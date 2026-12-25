# Permissions

All calSkins command permissions default to **OP level 2**. Prefix the nodes below with `calskins.` in a permission provider. Use `/cs docs permissions` in-game for a summary.

## Player nodes

| Commands | Nodes |
| --- | --- |
| `/skin`, `/skins`, `/skin menu`, `/skin gui` | `command` + `command.gui` (bare `/skin` uses `command.help` when menus are disabled) |
| `/skin set`, `/skin select`, `/skin <name>` | `command` + `command.set` |
| `/skin clear`, `/skin reset` | `command` + `command.clear` |
| `/skin undo`, `/skin revert` | `command` + `command.undo` |
| `/skin favourite`, `/skin favorite` | `command` + `command.favourite` |
| `/skin favourites`, `/skin favorites` | `command` + `command.favourites` |
| `/skin url`, `update`, `refresh`, `random`, `history`, `info`, `search`, `edit`, `upload`, `help` | `command` + `command.<action>` |
| `/skull` | `command.skull` |

## Admin nodes

`/cs` and `/calskins` require `admincommand` plus `admincommand.<action>`.

Admin actions: `allow`, `revoke`, `setskin`, `customname`, `setcustomname`, `status`, `reload`, `docs`, `dump`, `info`, `drop`, `applyskin`, `purgeolddata`, `help`. `refresh` and `skin` use the matching player permissions.

## Extra checks

- Explicit player targets require `command.<action>.other` or `command.other`.
- `command.set` is also checked by `/cs setskin`.
- `bypasscooldown` skips cooldowns. `bypassdisabled` permits skins listed in `disabled_skins`.
- When `per_skin_permissions = true`, a skin also checks `skin.<name>` (or `skin.url` for image URLs).
- `calskins.all` grants full calSkins access. `/cs allow <player> *` saves the same full access.

## Saved grants

`/cs allow <player>` grants personal player commands by UUID, including opening the wardrobe, selecting, clearing, refreshing and using favourites/history. It does not grant targeting other players, skulls, bypasses or admin actions.

`/cs allow <player> *` or `/cs allow <player> calskins.*` grants full calSkins administration. `/cs revoke <player>` removes the saved grant. These commands do not change OP status or external permission grants.

## Changing defaults

Add entries to `permission_defaults` in `plugins/calskins/config.toml` and restart:

```toml
permission_defaults = ["command=everyone", "command.gui=everyone", "command.set=everyone"]
```

Each entry is `node=value`, relative to `calskins.`. Values are `everyone`, `nobody`, `op`/`op2`, `op1`, `op3`, `op4`, or operator levels `0`–`5`. The aliases `calskins.*=op`, `*=op` and `all=op` set `calskins.all`. Never open administrative nodes to everyone on a public server.

## Permission providers

When a provider is present, explicit grants and denials (including wildcards such as `calskins.*`) take precedence. Nodes the provider leaves undefined fall back to the configured defaults and operator level. Saved `/cs allow` grants continue to work independently.
