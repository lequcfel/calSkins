<h1 align="center">
  <img src="assets/banner.jpg" width="100%" alt="calSkins: A skin wardrobe for Calcite servers. Steve, Alex and Notch stand in a pixel-art mountain landscape.">
</h1>

**calSkins is a native skin wardrobe for [Calcite](https://calcitemc.com) servers.** It gives players a clickable `/skins` menu, Mojang lookups, URL imports, favourites, history, textured heads and self-service refresh, without Java, SkinsRestorer or paper-bridge.

The plugin is written in [Calx](https://calxlang.com) and ships native Windows and Linux builds.

[![Release](https://img.shields.io/github/v/release/lequcfel/calSkins?label=release)](https://github.com/lequcfel/calSkins/releases/latest) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) ![Calcite API](https://img.shields.io/badge/Calcite%20API-1.15-3fb950) ![Minecraft](https://img.shields.io/badge/Minecraft-26.4.1-8957e5)

> [!IMPORTANT]
> calSkins 0.4.1 targets Calcite plugin API 1.15, Minecraft 26.4.1 and protocol 779. The release ZIP includes native modules for 64-bit Windows and Linux servers. A single `calskins.calcite` works on a fresh server, including colored default messages.

## Features

| | What it does |
| --- | --- |
| **Wardrobe** | `/skins` or `/skin` opens a tabbed GUI with the default catalog, history and favourites. Click a head to wear it. |
| **Default skins** | Steve, Alex, Notch, Feinberg, Tubbo_ and Technoblade are built in with signed textures. |
| **Player skins** | `/skin <name>` looks up a player through Mojang and keeps their canonical capitalization. Cached players can appear in the wardrobe. |
| **Custom images** | `/skin url <image URL> [slim\|classic]` imports a direct PNG through MineSkin. |
| **Wardrobe actions** | Clear, update, undo, history, favourites, random, info, search, edit links, upload help and gui/menu. |
| **Textured heads** | `/skull [skin] [recipient]` gives a signed player head. |
| **Skin refresh** | `/skin refresh [player]` closes open screens and replays the session with the new texture. Self refresh is built in. |
| **Administration** | `/cs allow`, `/cs revoke`, `/cs setskin`, `/cs customname`, `/cs applyskin`, `/cs drop`, `/cs purgeolddata`, `/cs status`, `/cs reload`, `/cs docs` and more. |
| **Permissions** | Every command defaults to OP level 2. Change defaults in the config, use a permission provider, or grant saved access with `/cs allow`. |
| **Messages** | Every reply and menu label is configurable in one `messages` list with Calcite colors and formatting. Built-in defaults are already styled, so only `calskins.calcite` is needed on a fresh server. |
| **Storage** | Selections, history, favourites, nicknames and grants are saved natively per player. A fresh world starts with no player history or favourites. |

Prefix and personal access work separately: `/cs allow Alex` gives Alex the player commands, while `/cs allow Alex *` grants full calSkins administration. `/cs revoke Alex` removes the saved grant. Operator status and external permissions still apply independently.

## Why native?

calSkins runs in Calcite's plugin host and uses native storage, commands, events and region-bound tasks. It does not load Bukkit plugins or run a Java sidecar.

- **No Java sidecar.** Skin lookup, image import, commands, the wardrobe, storage and packet refresh are handled by the plugin.
- **Protocol-aware refresh.** Skin changes refresh the target's own view through Calcite's packet API, including inventory and held-slot state.
- **Per-player records.** Player choices are stored separately, so adding more players does not rewrite one shared record.
- **Platform builds included.** The release package contains native modules for Windows x64 and Linux x64.
- **Configurable access.** Commands are safe by default and can be opened selectively through `permission_defaults`, a permission provider, or `/cs allow`.

## Install

1. Download `calskins.calcite` from the [latest release](https://github.com/lequcfel/calSkins/releases/latest).
2. Stop the server. Put `calskins.calcite` in its `plugins/` folder. Do not unpack it.
3. If `require-trusted-plugins=true`, add `calskins` to `trusted-plugins` in `calcite.properties` (or grant it in `plugins/capabilities.toml`).
4. Start the server. calSkins writes its settings to `plugins/calskins/config.toml`.
5. Run `/skins` as an operator, or give a player access with `/cs allow <player>`.

You can also build calSkins from source. See [Building](#building).

## Quick start

```
/skins                          Open your skin wardrobe
/skin set technoblade           Wear a bundled, cached or Mojang skin
/skin clear                     Remove the calSkins override
/skin refresh                   Refresh your own player model
/cs allow Alex                  Give Alex personal player commands
/cs allow Alex *                Give Alex full calSkins administration
/cs revoke Alex                 Remove Alex's saved grant
/cs status                      Show catalog and network status
```

All commands accept optional player targets where their permissions allow it. See [Commands](docs/commands.md) for aliases and arguments.

## Documentation

- [Commands](docs/commands.md): every player and admin command
- [Permissions](docs/permissions.md): nodes, defaults, saved grants and permission providers
- [Configuration](docs/configuration.md): options, messages and reload behavior
- [Architecture](docs/architecture.md): how the modules fit together

## Building

You need [Calx](https://calxlang.com). The pinned Calcite SDK is vendored in [`vendor/calcite-sdk`](vendor/calcite-sdk).

Type-check and run the provider tests from the repository root:

```sh
calx check calskins.calx
calx run provider_test.calx
```

Build a native module and pack it with the Calcite server:

```sh
mkdir -p package/native
calx build --plugin calskins.calx -o package/native/linux-x64.so
calcite --pack-plugin package
```

On Windows use PowerShell and build the DLL:

```powershell
New-Item -ItemType Directory -Force package/native
calx build --plugin calskins.calx -o package/native/windows-x64.dll
calcite --pack-plugin package
```

Rename `package.calcite` to `calskins.calcite`. Both native modules can share one package. The signed default textures are checked in, so building does not need network access.

## Contributing

Bug reports, documentation fixes, tests and feature contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. For security issues, follow [SECURITY.md](SECURITY.md).

## Credits

The default Steve, Alex and Technoblade texture properties originated in SkinsRestorer 15.12.7. Notch, Feinberg and Tubbo_ use signed Mojang session profiles. Player skins and names belong to their respective owners.

calSkins is not affiliated with SkinsRestorer, Mojang, Microsoft or Aaen Studios.

## License

[MIT](LICENSE). The vendored Calcite SDK is MIT-licensed by Aaen Studios; see [`vendor/calcite-sdk/LICENSE`](vendor/calcite-sdk/LICENSE).
