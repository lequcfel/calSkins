# Changelog

## 0.4.1 — 2026-12-25

- Built-in message defaults now include Calcite colors and formatting; a fresh install with only `calskins.calcite` generates a styled `config.toml`.
- Existing untouched plain generated configs are upgraded in memory to the styled defaults without rewriting the file; user-edited messages are preserved.
- Clicking a skin head now closes the wardrobe before applying and refreshing the skin, so the wearer sees the change immediately. Shift-click favourites still keep the menu open.

## 0.4.0 — 2026-12-25

Initial public release.

- Native Calcite skin wardrobe for Windows x64 and Linux x64.
- Default catalog: Steve, Alex, Notch, Feinberg, Tubbo_ and Technoblade.
- Mojang player lookup, MineSkin URL imports, favourites, history, random skins and textured heads.
- Protocol-aware `/skin refresh` and automatic self refresh after skin changes.
- Configurable messages, permissions, cooldowns and network settings.
- Admin access grants with `/cs allow` and `/cs revoke`, including full administration with `*`.
