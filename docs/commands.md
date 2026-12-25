# Commands

`/skin`, `/skins`, `/skull`, `/cs` and `/calskins` are native calSkins commands. Player commands operate on yourself; pass a target only when your permissions allow it. Targets can be account names, UUIDs, `-random`, `-all` or `+`-joined lists where the action supports them. Offline name lookup is available through `/cs info`.

## Player commands

| Command | Description |
| --- | --- |
| `/skin`, `/skins`, `/skin menu`, `/skin gui` | Open the tabbed wardrobe. If the menu is disabled, bare `/skin` shows help. |
| `/skin set <name>`, `/skin select <name>`, `/skin <name>` | Wear a bundled, cached or Mojang skin. Player names use canonical capitalization. |
| `/skin url <image URL> [slim\|classic]` | Import a direct PNG through MineSkin. `/skin <URL>` also works. |
| `/skin clear`, `/skin reset` | Remove the calSkins override and keep automatic restore off for this player until another skin is selected. |
| `/skin update` | Refresh the selected skin from Mojang, or look up your account name when no selection exists. |
| `/skin refresh [player]` | Refresh your own player model, or another player's if permitted. Closes open containers before the packet replay. |
| `/skin undo`, `/skin revert` | Restore the previous selection. |
| `/skin history` | List your previous selections. |
| `/skin favourite`, `/skin favorite` | Toggle the current selection as a favourite. |
| `/skin favourites`, `/skin favorites` | List favourites. |
| `/skin random` | Pick another allowed catalog skin. |
| `/skin info` | Show the current texture details. |
| `/skin search <tag>` | Search the visible catalog. |
| `/skin edit` | Open the current texture in Nova Skin. |
| `/skin upload` | Show the upload helper link. Use `/skin url` with the resulting direct image URL. |
| `/skin help` | Show the player command list. |
| `/skull [skin] [recipient]` | Give a textured player head in an empty inventory slot. Defaults to your selection or account name. |

Changing a skin refreshes the target's own view automatically. Other players see the updated skin through normal entity updates.

## Admin commands

`/cs` and `/calskins` share these actions. With no arguments they show the filtered admin help.

| Action | Description |
| --- | --- |
| `/cs allow <player>` | Save personal access for a player. |
| `/cs allow <player> *`, `/cs allow <player> calskins.*` | Save full calSkins administration, including grants and data removal. |
| `/cs revoke <player>` | Remove a player's saved access grant. |
| `/cs setskin <player> <skin>` | Set another online player's skin. |
| `/cs customname <nickname>` | Save your own cosmetic nickname. `/cs customname reset` or your account name clears it. |
| `/cs setcustomname <player> <nickname\|reset>` | Change or clear another player's cosmetic nickname. |
| `/cs applyskin <target>` | Reapply a target's saved skin. |
| `/cs drop player <name or UUID>` | Reset a saved player wardrobe. |
| `/cs drop skin <name>` | Remove a stored custom or URL texture. |
| `/cs purgeolddata <days>` | Remove up to 128 old cached player textures per call. Custom and URL textures are kept. |
| `/cs info player <name or UUID>`, `/cs info skin <name>` | Inspect stored player or skin data. `props` and `lookup` alias `info`. |
| `/cs status` | Show presets, custom/cached counts and network settings. |
| `/cs dump` | Show local diagnostics. |
| `/cs docs permissions` | Show a permission summary. |
| `/cs reload` | Reload the session config override. |
| `/cs help` | Show admin help. |
| `/cs refresh [player]` | Alias for `/skin refresh [player]`. |
| `/cs skin [name]` | Alias for `/skin [name]`. |

Repeated `/cs allow` and `/cs revoke` calls report whether access was already granted or absent. A full administration grant is never downgraded by a later personal grant.

Nicknames are cosmetic only. Chat, commands and permission lookups continue to use the account name.

## Console

Console commands need an explicit target where a player is required, for example `/skin set technoblade Alex`.
