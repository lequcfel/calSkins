calSkins is a native skin wardrobe for Calcite servers. It gives players a clickable `/skins` menu, Mojang lookups, URL imports, favourites, history, signed textured heads and self-service refresh. It ships native modules for Windows x64 and Linux x64 and needs no Java, SkinsRestorer or paper-bridge.

## Features

- **Wardrobe:** `/skins` or `/skin` opens a tabbed GUI with Catalog, History and Favourites. Click a head to wear it; Shift-click toggles a favourite. The menu closes before applying the selected skin so your own model refreshes straight away.
- **Default skins:** Steve, Alex, Notch, Feinberg, Tubbo_ and Technoblade are embedded with signed textures.
- **Player skins:** `/skin <name>` looks up a player through Mojang and keeps their canonical capitalization. Cached players can appear in the wardrobe.
- **Custom images:** `/skin url <image URL> [slim|classic]` imports a direct PNG through MineSkin.
- **Textured heads:** `/skull [skin] [recipient]` gives a signed player head.
- **Refresh:** `/skin refresh [player]` refreshes a player model through Calcite's packet API.
- **Admin:** `/cs allow`, `/cs revoke`, `/cs setskin`, `/cs customname`, `/cs applyskin`, `/cs drop`, `/cs purgeolddata`, `/cs status`, `/cs reload` and `/cs docs`.
- **Permissions:** every command defaults to OP level 2. Change defaults in the config, use a permission provider, or grant access with `/cs allow <player>`. `/cs allow <player> *` grants full calSkins administration.
- **Messages:** every reply and menu label is configurable in one `messages` list with Calcite colors and formatting. Built-in defaults are styled, so a fresh install with only `calskins.calcite` works immediately.
- **Storage:** selections, history, favourites, nicknames, cooldowns and grants are stored natively per player. A fresh world starts with empty history and favourites.

## Install

1. Put `calskins.calcite` in your server's `plugins/` folder.
2. Restart Calcite. calSkins writes its settings to `plugins/calskins/config.toml`.
3. Run `/skins` as an operator, or give a player access with `/cs allow <player>`.

calSkins 0.4.1 targets Calcite plugin API 1.15, Minecraft 26.4.1 and protocol 779. Source, command reference and configuration docs are in the [GitHub repository](https://github.com/lequcfel/calSkins).

MIT licensed. Not affiliated with SkinsRestorer, Mojang, Microsoft or Aaen Studios.
