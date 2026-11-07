# Commands & Permissions

## Player commands

The main command is `/island`. Aliases: `/is`, `/ob`, `/oneblock`.

| Command | Description |
|---|---|
| `/is` | Opens the island dashboard. Without an island it opens the *Create Your Island* menu. |
| `/is create [oneblock\|classic]` | Creates an island. Without a type: the menu (two modes) or the default mode. |
| `/is go` | Teleports to the island spawn. Aliases: `home`, `tp`. |
| `/is center` | Teleports to the island center. |
| `/is setspawn` | Sets the island spawn to your position (you must stand on your own island). Alias: `sethome`. |
| `/is invite <player>` | Sends a co-op invite (leader only). The target gets clickable **[ACCEPT]** / **[DENY]** buttons. Alias: `add`. |
| `/is accept` · `/is deny` | Accept or decline an invite. Aliases: `join` · `decline`. |
| `/is kick <player>` | Removes a member or trusted visitor (leader only). Alias: `remove`. |
| `/is promote <player>` | Stranger → Visitor (trusted), Visitor → Member. Alias: `trust`. |
| `/is demote <player>` | Member → Visitor, Visitor → removed. Alias: `untrust`. |
| `/is transfer <player>` | Makes a member the new leader. Alias: `makeleader`. |
| `/is visit <player>` | Visits another player's island (if visitors are allowed). Alias: `warp`. |
| `/is leave` | Leaves your island team (members only; leaders must transfer or delete). Alias: `quit`. |
| `/is members` · `/is upgrades` · `/is settings` | Opens that menu directly. |
| `/is info` | Shows level, XP, phase and team size in chat. Alias: `level`. |
| `/is delete` | Deletes your island. Must be typed **twice** within 15 seconds. Aliases: `reset`, `disband`. |
| `/is help` | Shows the command list. |

## Admin commands

`/aethersky` (alias `/asky`). Requires `aether.admin`.

| Command | Description |
|---|---|
| `/aethersky reload` | Reloads `config.yml`, messages, `phases.yml` (loot tables), upgrades, block values and the Discord hook. |
| `/aethersky setphase <player> <phase>` | Sets the OneBlock phase of a player's island. `<phase>` is the phase id (`nether`) or its number (`3`). Progress is reset to 0 and the first block of the phase is placed. |
| `/aethersky info <player>` | Shows the island info of a player. |
| `/aethersky tp <player>` | Teleports you to a player's island spawn. |
| `/aethersky discordtest` | Sends a test message to Discord (see [[Discord Integration|AetherSky-Discord-Integration]]). |

The admin commands also work from the console (except `tp`).

## Permissions

| Permission | Default | Description |
|---|---|---|
| `aether.island` | everyone | Use `/island`. |
| `aether.island.create.oneblock` | everyone | Create a OneBlock island. |
| `aether.island.create.classic` | everyone | Create a Classic Skyblock island. |
| `aether.admin` | OP | All `/aethersky` commands. Includes `aether.admin.bypass`. |
| `aether.admin.bypass` | OP | Bypass island protection, visitor locks and the "visitors not allowed" setting. |
| `aether.inventory.bypass` | nobody | Keep one shared inventory instead of a separate island inventory. Not given to OPs automatically. |

**Tip:** to offer only OneBlock to normal players, negate `aether.island.create.classic` in your permission plugin, or remove `CLASSIC` from `island.modes`.
