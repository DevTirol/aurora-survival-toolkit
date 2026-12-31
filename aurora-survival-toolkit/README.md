# Aurora Survival Toolkit

A modular collection of quality-of-life commands for Minecraft Java survival servers, powered by the [Skript](https://github.com/SkriptLang/Skript) plugin.

Aurora Survival Toolkit is designed as a lightweight starting point for server owners who want useful essentials without installing a large collection of separate plugins.

## Features

### Player commands
| Command | Permission | Description |
| --- | --- | --- |
| `/spawn` | `aurora.spawn` | Teleport to the server spawn |
| `/sethome` | `aurora.home` | Save your personal home |
| `/home` | `aurora.home` | Teleport to your personal home |
| `/delhome` | `aurora.home` | Delete your personal home |
| `/warp <name>` | `aurora.warp` | Teleport to a public warp |
| `/warps` | `aurora.warp` | List available warps |
| `/tpa <player>` | `aurora.tpa` | Request to teleport to a player |
| `/tpaccept` | `aurora.tpa` | Accept the latest teleport request |
| `/tpdeny` | `aurora.tpa` | Deny the latest teleport request |
| `/workbench` | `aurora.utility` | Open a crafting table |
| `/enderchest` | `aurora.utility` | Open your ender chest |
| `/heal` | `aurora.heal` | Restore your health |
| `/feed` | `aurora.feed` | Restore your hunger |

### Staff commands
| Command | Permission | Description |
| --- | --- | --- |
| `/aurora setspawn` | `aurora.admin` | Set the server spawn |
| `/aurora setwarp <name>` | `aurora.admin` | Create or update a warp |
| `/aurora delwarp <name>` | `aurora.admin` | Delete a warp |
| `/aurora reload` | `aurora.admin` | Reload this script |

### Join messages
- Sends a welcome message when a player joins.
- Sends a first-join message to new players.

## Requirements

- Minecraft **Java Edition** server.
- Paper or Spigot server software.
- The Skript plugin installed on the server.

This is a Skript project, not a standalone Bukkit/Spigot plugin, Forge mod, Fabric mod, or datapack.

## Installation

1. Set up a Paper or Spigot Minecraft Java server.
2. Install the Skript plugin following its official instructions.
3. Start the server once so Skript can create its folders.
4. Stop the server.
5. Copy `scripts/aurora.sk` into `plugins/Skript/scripts/`.
6. Start the server and run `/sk reload aurora` in the console, or use `/skript reload aurora`.
7. Set your spawn with `/aurora setspawn`.

## Permissions

The permission nodes are listed in the command tables above. Use a permissions manager such as LuckPerms to assign them to player groups.

Suggested starting setup:
- Default players: `aurora.spawn`, `aurora.home`, `aurora.warp`, `aurora.tpa`, `aurora.utility`
- Trusted staff: `aurora.heal`, `aurora.feed`
- Administrators: `aurora.admin`

Permission setup is intentionally left to the server owner.

## Configuration and customization

Open `scripts/aurora.sk` and edit the `options` section near the top to change the chat prefix and message text. Warp locations and player homes are stored by Skript variables.

## Compatibility

The script uses standard Skript syntax and built-in expressions. Skript syntax can change between releases, so test the script on a staging server with the Skript version you plan to use before installing it on a live server.

## Project structure

```text
aurora-survival-toolkit/
├── scripts/
│   └── aurora.sk
├── docs/
│   └── PERMISSIONS.md
├── .gitignore
├── LICENSE
└── README.md
```

## Contributing

Issues and pull requests are welcome. Please include:
- Your Minecraft server software and version.
- Your Skript version.
- The exact error from the server console, if reporting a bug.
- Steps to reproduce the issue.

## Disclaimer

This project is provided as-is. Always make a backup and test changes on a private server before using them on a public server.

## License

Released under the MIT License. See [LICENSE](LICENSE).
