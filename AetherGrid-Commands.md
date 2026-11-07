# Commands & Permissions

## Player commands

The main command is `/grid`. Aliases: `/g`, `/gridis`.

| Command | Description |
|---|---|
| `/grid` | Opens the dashboard. Without a grid it **creates one** and teleports you to it. |
| `/grid home` | Teleports to your Core Tile. |
| `/grid invite <player>` | Invites an online player (owner only). The target gets a clickable **[ACCEPT]** button. Invites expire after 60 seconds. |
| `/grid accept` | Accepts your pending invite. You cannot already be part of a grid. |
| `/grid kick <player>` | Removes a member (owner only). Kicked players standing on the grid are sent to the main world spawn. |
| `/grid leave` | Leaves the grid you are a member of. The owner cannot leave. |
| `/grid visit <player>` | Teleports to another player's grid, if it allows visitors. |
| `/grid help` | Shows the command list. |

## Admin commands

`/aethergrid`. Requires `aether.admin`. All admin commands work from the console.

| Command | Description |
|---|---|
| `/aethergrid info` | Version, number of grids and modules, async engine time, job queue, display entities, synergy rules, database and economy. |
| `/aethergrid reload` | Reloads `config.yml`, messages, `modules.yml`, synergies, sounds, the action bar and the engine. All holograms are respawned. |
| `/aethergrid give <player> <module> [level]` | Gives a Module Core Block. `<module>` is the id from `modules.yml` (e.g. `ore_quarry`). |
| `/aethergrid delete <player>` | Deletes a player's grid (they must be the owner). The blocks are cleared gradually and the grid slot is reused later. **Cannot be undone.** |

## Permissions

| Permission | Default | Description |
|---|---|---|
| `aether.grid.use` | everyone | Use `/grid`. |
| `aether.grid.visit` | everyone | Use `/grid visit`. |
| `aether.grid.bypass` | OP | Build and interact on every grid, visit closed grids, remove other players' modules. |
| `aether.admin` | OP | All `/aethergrid` commands. Includes `aether.grid.bypass`. |

> **Note:** other AetherDevStudio plugins also use `aether.admin`. A warning like *"tried to register permission 'aether.admin' but it's already registered"* is harmless: the permission simply covers all AetherDevStudio admin commands.

## Protection rules

Inside the grid world (`aether_grid`):

- Only the **owner and members** can place, break, use buckets, open containers/doors, hit animals, or break item frames/paintings, and only on **unlocked tiles** of their own grid.
- The void between grids is locked for everyone (except `aether.grid.bypass`).
- Module **cores and output chests** cannot be broken normally, are immune to explosions and cannot be moved by pistons.
- Players who fall below `world.void-rescue-y` (default `0`) are teleported to their Core Tile (or the grid they are visiting).
- Players who die in the grid world respawn on their Core Tile (unless they have a bed/anchor).