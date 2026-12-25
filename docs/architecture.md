# Architecture

calSkins is a native Calcite plugin written in Calx. It targets plugin API 1.15 and protocol 779 (Minecraft 26.4.1). The release package contains compiled modules for Windows x64 and Linux x64 under `native/`.

## Modules

| File | Responsibility |
| --- | --- |
| `calskins.calx` | Plugin entry point, command registration, permissions and command handlers. |
| `engine.calx` | Skin lookup, selection, refresh jobs, messages and per-player actions. |
| `menu.calx` | Wardrobe inventory layout, tabs, icons and click handling. |
| `packets.calx` | Protocol-aware self refresh, session capture and inventory state replay. |
| `model.calx` | Config schema, saved records, skin lookup helpers and bundled catalog handling. |
| `messages.calx` | Message templates, prefixing and placeholder rendering. |
| `provider.calx` | Mojang profile lookup and MineSkin image import. |
| `presets.calx` | Signed texture properties for the built-in skins. |

## Runtime design

- Commands are registered as native Calcite commands with permission nodes under `calskins.`.
- Per-player choices, history, favourites, nicknames, cooldowns and grants are stored in host-owned Calcite records keyed by player UUID.
- The wardrobe uses Calcite's virtual inventory API. Opening the menu, clicking heads and changing tabs are handled without Java or Bukkit.
- Skin changes use the protocol-aware refresh path when `packet_refresh = true`. The plugin closes open containers, captures inventory and session details, replays them and sends the updated skin. If capture is unavailable, refresh falls back to the dimension round trip when appropriate.
- Cached player skins and URL imports are stored as global records, while bundled presets remain embedded in the plugin.
- All network calls are optional. With `network = false`, only bundled and already stored skins are usable.

The Calcite SDK used for building is vendored in `vendor/calcite-sdk` under its MIT license.
