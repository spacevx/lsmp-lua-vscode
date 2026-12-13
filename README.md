# LS:MP Lua

VS Code extension for LS:MP, with Luax IntelliSense for Lua 5.5.

## Settings

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| `lsmp.enable` | `"auto"` \| `"always"` \| `"never"` | `"auto"` | `auto`: when a `manifest.json` lists scripts. `always` / `never` force it. |
| `lsmp.natives` | boolean | `true` | Include GTA V natives. |
| `lsmp.autoUpdate` | boolean | `true` | Update definitions from lsmp.gg automatically. |
| `lsmp.updateIntervalHours` | number | `1` | Hours between checks. `0`: only when a workspace opens. |
| `lsmp.serverPath` | string | `""` | Path to `lsmp-server.exe`. Empty: auto-detect. |
| `lsmp.eventTypes` | boolean | `true` | Infer event handler parameters and call results. |

## Credits

Inspired by [cfxlua-vscode](https://github.com/overextended/cfxlua-vscode) by [Overextended](https://github.com/overextended), the Lua extension for FiveM and RedM. Thanks to them for showing how to build a game platform's Lua tooling on top of the Lua language server.

## License

[MIT](LICENSE)
