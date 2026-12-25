# Contributing to calSkins

Thanks for helping improve calSkins.

## Before you start

- Search existing issues and pull requests before opening a new one.
- For a bug report, include your Calcite and Minecraft version, the server OS, the exact command used and relevant `logs/latest.log` lines.
- Do not attach your private `config.toml` if it contains a MineSkin API key or server-specific secrets.
- For a security issue, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## Pull requests

1. Keep changes focused and describe what they fix or add.
2. Run `calx check calskins.calx` and `calx run provider_test.calx`.
3. Test in-game or on an isolated server when changing command permissions, inventory handling, packet refresh, storage or the config format.
4. Update the README or docs when behavior, defaults or configuration changes.
5. Do not commit API keys, server addresses, player data, world files or compiled plugin packages.

Contributions are accepted under the repository's [MIT license](LICENSE).
