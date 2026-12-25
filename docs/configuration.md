# Configuration

CalSkins generates `plugins/calskins/config.toml` on first load. Built-in message defaults include Calcite colors and formatting, so only `calskins.calcite` is needed on a fresh server. Configs whose messages still match older built-in plain defaults are upgraded in memory on load; messages you edited yourself are kept. The main file is read when the plugin loads, so restart after changing it.

For a live edit, copy the whole edited file to `plugins/calskins/files/config.toml` and run `/cs reload`. That session override has a 32 KB limit; omitted keys use defaults. Keep both files private if you configure a MineSkin API key.

## General settings

| Option | Default | Description |
| --- | --- | --- |
| `enable_menu` | `true` | Enable the `/skins` GUI. |
| `enable_skulls` | `true` | Allow `/skull`. |
| `apply_on_join` | `true` | Restore the player's saved skin when they join. |
| `restore_offline_players` | `true` | Try a Mojang lookup on join when the player has no account skin. |
| `default_skin` | `""` | Skin key applied when a player has no texture or saved selection. |
| `network` | `true` | Allow remote Mojang and MineSkin requests. Set `false` for local-only use. |
| `mineskin_api_key` | `""` | Optional MineSkin v2 API key. |
| `mineskin_unlisted` | `true` | Ask MineSkin to keep imported textures unlisted. |
| `allowed_hosts` | `[]` | Exact allowed image hostnames. Empty permits supported HTTP(S) hosts. |
| `disabled_skins` | `[]` | Skin names that require `bypassdisabled`. |
| `per_skin_permissions` | `false` | Require `skin.<name>` / `skin.url` for each skin. |
| `skin_cooldown` | `30` | Seconds between skin changes. |
| `skull_cooldown` | `30` | Seconds between `/skull` requests. |
| `error_cooldown` | `5` | Seconds before retrying after an error. |
| `cache_minutes` | `15` | Cached lookup lifetime in minutes. |
| `uuid_cache_seconds` | `60` | UUID lookup cache lifetime in seconds. |
| `max_history` | `36` | Maximum stored history entries per player. |
| `max_favourites` | `180` | Maximum stored favourites per player. |
| `show_cached_players` | `true` | Include cached player profiles in the wardrobe and catalog. Set `false` to show only bundled and custom skins. |
| `refresh_cooldown` | `10` | Seconds between `/skin refresh` calls. |
| `packet_refresh` | `true` | Use the protocol-aware refresh path. Set `false` to always use the dimension round trip. |
| `permission_defaults` | `[]` | Override permission defaults at plugin load. See [Permissions](permissions.md). |

Image URL imports are sent to MineSkin, including their query string, and saved for later refresh. Use public direct image links. Provider rate limits, credentials and availability affect remote lookups and imports.

## Messages

Every message template lives once in the `messages` list as `"key=template"`. Edit the text after `key=` in place. If a key is missing, its built-in default is used.

Calcite markup supports named colors (`<red>`, `<gold>`, `<blue>`, ...), hex colors (`<#ff8800>text</#ff8800>`), `<bold>`, `<italic>`, `<underlined>` and `<reset>`. Placeholder values are inserted as literal text. Keep `%actions%` in filtered help so players only see actions they can use. Wrap placeholders for color, for example `<blue>%player%</blue>`.

Example:

```toml
messages = [
    "prefix=<gray>[<bold><white>cal</white><blue>Skins</blue></bold>] </gray><reset>",
    "denied=<red>You do not have permission.</red>",
    "applied=Skin set to <blue>%skin%</blue> for <blue>%player%</blue>.",
]
```

## Storage

Back up `plugins-data/calskins/` together with the world. Calcite stores per-UUID selections, history, favourites, cooldowns and saved grants there. The global index holds up to 4,096 stored skins. Bundled presets are embedded in the plugin.

A fresh installation starts with the six bundled presets and no player history or favourites. Updating the plugin keeps existing server records. No player data or API keys are shipped in the release package.
