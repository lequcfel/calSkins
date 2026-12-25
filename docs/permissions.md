# Permissions

Every calSkins command and menu action checks a specific permission node. All command nodes default to **OP level 2**. Nodes are shown with their full `calskins.` prefix so they can be copied directly into a permission provider.

A player passes a check if any of these is true:

1. They have `calskins.all`.
2. They have a full saved grant from `/cs allow <player> *`.
3. They have the exact listed node, or the node is covered by a saved personal grant (see [Saved grants](#saved-grants)).

The server console passes player permission checks. A command that needs a player target still needs that target when run from console.

## Player commands

| Command | Required permissions | Additional checks |
| --- | --- | --- |
| `/skin` (menu enabled) | `calskins.command` + `calskins.command.gui` | `enable_menu = true` |
| `/skin` (menu disabled) | `calskins.command` + `calskins.command.help` | — |
| `/skins`, `/skin menu`, `/skin gui` | `calskins.command` + `calskins.command.gui` | `enable_menu = true` |
| `/skin set <skin>` | `calskins.command` + `calskins.command.set` | Target other: `calskins.command.set.other` or `calskins.command.other` |
| `/skin select <skin>` | `calskins.command` + `calskins.command.set` | Target other: `calskins.command.set.other` or `calskins.command.other` |
| `/skin <skin>` | `calskins.command` + `calskins.command.set` | Unknown first word is treated as a skin name. Target other: `calskins.command.set.other` or `calskins.command.other` |
| `/skin clear` | `calskins.command` + `calskins.command.clear` | Target other: `calskins.command.clear.other` or `calskins.command.other` |
| `/skin reset` | `calskins.command` + `calskins.command.clear` | Target other: `calskins.command.clear.other` or `calskins.command.other` |
| `/skin undo` | `calskins.command` + `calskins.command.undo` | Target other: `calskins.command.undo.other` or `calskins.command.other` |
| `/skin revert` | `calskins.command` + `calskins.command.undo` | Target other: `calskins.command.undo.other` or `calskins.command.other` |
| `/skin update` | `calskins.command` + `calskins.command.update` | Target other: `calskins.command.update.other` or `calskins.command.other` |
| `/skin refresh [player]` | `calskins.command` + `calskins.command.refresh` | Target other: `calskins.command.refresh.other` or `calskins.command.other`. `calskins.bypasscooldown` skips the refresh cooldown |
| `/skin url <url> [slim\|classic]` | `calskins.command` + `calskins.command.url` | Target other: `calskins.command.url.other` or `calskins.command.other` |
| `/skin random` | `calskins.command` + `calskins.command.random` | Target other: `calskins.command.random.other` or `calskins.command.other` |
| `/skin history` | `calskins.command` + `calskins.command.history` | Target other: `calskins.command.history.other` or `calskins.command.other` |
| `/skin favourite` | `calskins.command` + `calskins.command.favourite` | Target other: `calskins.command.favourite.other` or `calskins.command.other` |
| `/skin favorite` | `calskins.command` + `calskins.command.favourite` | Target other: `calskins.command.favourite.other` or `calskins.command.other` |
| `/skin favourites` | `calskins.command` + `calskins.command.favourites` | Target other: `calskins.command.favourites.other` or `calskins.command.other` |
| `/skin favorites` | `calskins.command` + `calskins.command.favourites` | Target other: `calskins.command.favourites.other` or `calskins.command.other` |
| `/skin info` | `calskins.command` + `calskins.command.info` | Target other: `calskins.command.info.other` or `calskins.command.other` |
| `/skin search <tag>` | `calskins.command` + `calskins.command.search` | — |
| `/skin edit` | `calskins.command` + `calskins.command.edit` | — |
| `/skin upload` | `calskins.command` + `calskins.command.upload` | — |
| `/skin upload <url> [slim\|classic]` | `calskins.command` + `calskins.command.upload` + `calskins.command.url` | Target other: `calskins.command.upload.other` or `calskins.command.other` |
| `/skin help` | `calskins.command` + `calskins.command.help` | — |
| `/skull [skin]` | `calskins.command.skull` | — |
| `/skull [skin] <recipient>` | `calskins.command.skull` | Recipient: `calskins.command.skull.other` or `calskins.command.other` |

### Aliases under `/cs`

These aliases use the player command permissions, not the admin permissions:

| Command | Same permissions as |
| --- | --- |
| `/cs refresh [player]`, `/calskins refresh [player]` | `/skin refresh [player]`: `calskins.command` + `calskins.command.refresh` (and `.other` for targets) |
| `/cs skin [skin]`, `/calskins skin [skin]` | `/skin [skin]`: `calskins.command` + `calskins.command.set` (and `.other` for targets) |

## Admin commands

`/cs` and `/calskins` use the same admin action permissions. Every admin action requires the base `calskins.admincommand` node **and** the action's own node, except where noted under [Saved grants](#saved-grants).

| Command | Required permissions | Additional checks |
| --- | --- | --- |
| `/cs`, `/calskins` (no arguments) | `calskins.admincommand` + `calskins.admincommand.help` | — |
| `/cs help` | `calskins.admincommand` + `calskins.admincommand.help` | — |
| `/cs allow <player>` | `calskins.admincommand` + `calskins.admincommand.allow` | — |
| `/cs allow <player> *` | `calskins.admincommand` + `calskins.admincommand.allow` | — |
| `/cs allow <player> calskins.*` | `calskins.admincommand` + `calskins.admincommand.allow` | — |
| `/cs revoke <player>` | `calskins.admincommand` + `calskins.admincommand.revoke` | — |
| `/cs setskin <player> <skin>` | `calskins.admincommand` + `calskins.admincommand.setskin` + `calskins.command` + `calskins.command.set` | Target other: `calskins.command.set.other` or `calskins.command.other` |
| `/cs customname <nickname>` | `calskins.admincommand` + `calskins.admincommand.customname` | Self only, not console |
| `/cs customname reset` | `calskins.admincommand` + `calskins.admincommand.customname` | Self only, not console |
| `/cs setcustomname <player> <nickname\|reset>` | `calskins.admincommand` + `calskins.admincommand.setcustomname` | — |
| `/cs applyskin <target>` | `calskins.admincommand` + `calskins.admincommand.applyskin` | — |
| `/cs status` | `calskins.admincommand` + `calskins.admincommand.status` | — |
| `/cs dump` | `calskins.admincommand` + `calskins.admincommand.dump` | — |
| `/cs reload` | `calskins.admincommand` + `calskins.admincommand.reload` | — |
| `/cs docs` | `calskins.admincommand` + `calskins.admincommand.docs` | — |
| `/cs docs permissions` | `calskins.admincommand` + `calskins.admincommand.docs` | — |
| `/cs info player <name or UUID>` | `calskins.admincommand` + `calskins.admincommand.info` | — |
| `/cs info skin <name>` | `calskins.admincommand` + `calskins.admincommand.info` | — |
| `/cs props ...`, `/cs lookup ...` | `calskins.admincommand` + `calskins.admincommand.info` | Aliases for `/cs info` |
| `/cs drop player <name or UUID>` | `calskins.admincommand` + `calskins.admincommand.drop` | — |
| `/cs drop skin <name>` | `calskins.admincommand` + `calskins.admincommand.drop` | — |
| `/cs remove ...` | `calskins.admincommand` + `calskins.admincommand.drop` | Alias for `/cs drop` |
| `/cs purgeolddata <days>` | `calskins.admincommand` + `calskins.admincommand.purgeolddata` | — |

## Wardrobe menu actions

Opening the menu checks `calskins.command` + `calskins.command.gui`. Each button then checks its own action in addition to those two menu permissions:

| Menu action | Additional permission |
| --- | --- |
| Click a skin head to wear it | `calskins.command.set` |
| Shift-click a skin head to add/remove a favourite | `calskins.command.favourite` |
| Clear skin button | `calskins.command.clear` |
| Remove name button | `calskins.admincommand.customname` |
| Remove name and clear skin button | `calskins.admincommand.customname` + `calskins.command.clear` |
| History tab | `calskins.command.history` to display entries |
| Favourites tab | `calskins.command.favourites` to display entries |

## Shared checks

These nodes apply on top of command permissions where relevant:

| Node | Effect |
| --- | --- |
| `calskins.all` | Grants every player command, admin command and menu action check. |
| `calskins.command.other` | Grants targeting another player for every player action. |
| `calskins.command.<action>.other` | Grants targeting another player for that action only, for example `calskins.command.set.other`, `calskins.command.clear.other`, `calskins.command.refresh.other`, `calskins.command.url.other`, `calskins.command.random.other`, `calskins.command.skull.other`. |
| `calskins.bypasscooldown` | Skips skin, skull and refresh cooldowns. |
| `calskins.bypassdisabled` | Allows using skins listed in `disabled_skins`. |
| `calskins.skin.<name>` | Required for that skin when `per_skin_permissions = true`. |
| `calskins.skin.url` | Required for URL skins when `per_skin_permissions = true`. |

`calskins.command.skull` is independent: `/skull` does **not** require `calskins.command` or `calskins.command.gui`, only `calskins.command.skull` (plus `calskins.command.skull.other` or `calskins.command.other` when giving a head to another player).

## Saved grants

| Grant | What it allows |
| --- | --- |
| `/cs allow <player>` | Personal grant. Passes these nodes: `calskins.command`, `calskins.command.gui`, `calskins.command.set`, `calskins.command.url`, `calskins.command.clear`, `calskins.command.update`, `calskins.command.refresh`, `calskins.command.undo`, `calskins.command.random`, `calskins.command.favourite`, `calskins.command.favourites`, `calskins.command.history`, `calskins.command.search`, `calskins.command.edit`, `calskins.command.upload`, `calskins.command.help`, `calskins.admincommand.customname`, and `calskins.admincommand.help`. |
| `/cs allow <player> *` or `/cs allow <player> calskins.*` | Full grant. Passes every player, admin, target and bypass check, including all admin actions. A later personal grant never downgrades it. |
| `/cs revoke <player>` | Removes the saved grant. It does not change OP status or permission-provider grants. |

A personal grant does **not** give `calskins.command.skull`, any `.other` target node, `calskins.command.other`, `calskins.bypasscooldown`, `calskins.bypassdisabled`, `calskins.skin.*`, or any admin action other than `customname` (your own nickname) and `help`.

## Changing defaults

Add entries to `permission_defaults` in `plugins/calskins/config.toml` and restart:

```toml
permission_defaults = ["command=everyone", "command.gui=everyone", "command.set=everyone"]
```

Each entry is `node=value`, relative to `calskins.`. Values are `everyone`, `nobody`, `op`/`op2`, `op1`, `op3`, `op4`, or operator levels `0`–`5`. The aliases `calskins.*=op`, `*=op` and `all=op` set `calskins.all`. Never open administrative nodes to everyone on a public server.

## Permission providers

When a provider is present, explicit grants and denials (including wildcards such as `calskins.*`) take precedence. Nodes the provider leaves undefined fall back to the configured defaults and operator level. Saved `/cs allow` grants continue to work independently.
