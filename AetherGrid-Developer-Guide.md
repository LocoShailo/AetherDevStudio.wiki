# Developer Guide

For developers who build AetherGrid from source or want to understand how it works.

## Building

Requirements: **JDK 21+** and **Maven 3.9+**.

```bash
mvn clean package
# -> target/AetherGrid-<version>.jar
```

The build compiles against `paper-api` **1.21.4** for the widest compatibility. To check that it also compiles against a newer API:

```bash
mvn clean package -Dpaper.version=1.21.11-R0.1-SNAPSHOT
```

| Dependency | Scope | Notes |
|---|---|---|
| `io.papermc.paper:paper-api` | provided | Includes Adventure + MiniMessage. |
| `com.github.MilkBowl:VaultAPI` | provided | Soft dependency. |
| `com.zaxxer:HikariCP` | shaded | Relocated to `dev.aether.grid.libs.hikari`. |
| `sqlite-jdbc`, `mysql-connector-j` | provided | Downloaded by Paper at runtime through `libraries:` in `plugin.yml`. |

## Project structure

```text
dev.aether.grid
├── AetherGrid.java                  Main class: startup order, reload, shutdown
├── command/   GridCommand, AdminCommand
├── config/    Messages               MiniMessage, all player text (thread-safe swap on reload)
├── db/        DatabaseManager        HikariCP, SQLite/MySQL, async transactional saves, migrations
├── display/   GridDisplayRenderer    ItemDisplay crystals + TextDisplay labels
├── economy/   Cost, EconomyHook      money + essence + item prices, optional Vault
├── engine/    TickingEngine          async producer stage + time-budgeted main-thread stage
├── fx/        SoundEffectHandler     layered positional Adventure sounds
│              TileActionBarHud       live action bar
├── grid/      Grid, GridTile, TileKey, GridManager (geometry, lifecycle, XP, teams)
├── gui/       GridGUIHandler, Menu   all chest menus (InventoryHolder based)
├── listener/  ModuleBlockListener, GridProtectionListener, PlayerListener
├── module/    TileModule             immutable module definition (safe to read async)
│              ModuleRegistry         modules.yml parser + core items (PDC tagged)
│              AdvancedTileModules    GENERATOR / CONVERTER / TURRET behaviour
├── synergy/   TileSynergyManager     neighbour checks, cached per grid
├── util/      ItemBuilder
└── world/     VoidWorldGenerator, TileBuilder (budgeted block placer)
```

## Threading rules

The core rule: **async code decides, the main thread acts.**

| Runs async (`AetherGrid-Ticker`) | Runs on the main thread |
|---|---|
| Timers, loot rolls (`TileModule.roll`), power (`Grid.tryConsumePower`, atomic), synergy maps, HUD components, hologram keyframes | Chest inserts, inventory reads, entity spawns, `setTransformation`, block changes, sending action bars |

- The async stage returns a `Runnable` job; the engine drains jobs on the main thread within `delivery-budget-ms`.
- Every job checks again that its grid and tile still exist before touching the world.
- `TileModule`, synergy results and `Messages` maps are immutable snapshots, so readers need no locks.
- `Grid` fields read async are `volatile`, `AtomicLong`, `ConcurrentHashMap` or `CopyOnWriteArraySet`.

## Geometry

```text
grid centre X = (slot % grids-per-row) * grid-spacing
grid centre Z = (slot / grids-per-row) * grid-spacing
tile centre   = grid centre + (tileX, tileZ) * tile-size
core block    = (tile centre X, platform-y + 1, tile centre Z)
output chest  = core block + (1, 0, 0)
```

`TileKey(0, 0)` is the Core Tile. A tile is unlocked when `max(|x|, |z|) <= (size - 1) / 2`.

## Module core items

Core items carry two PersistentDataContainer keys: `aethergrid:grid_module` (module id) and `aethergrid:grid_module_level`. Placing one is cancelled and the core is placed at the tile centre by `GridManager.installModule`.

## Adding a new module type

1. Add the value to `TileModule.Type` and, if needed, a spec record + parsing in `ModuleRegistry.parse`.
2. Add an async `tickXxx(Grid, GridTile, TileModule, TileBonus)` method in `AdvancedTileModules` that returns a main-thread `Runnable` (or `null`).
3. Add the case to the `switch` in `TickingEngine.tickAsync`.
4. Return the right value from `TileModule.usesChest()`.

## Compatibility notes

- Gamerules are set **by name** (`GameRule.getByName`) because rules are renamed or removed between versions (for example `spawnChunkRadius` no longer exists since 1.21.9). Do not reference `GameRule` constants directly.
- Sounds use Adventure `Key`s instead of the `Sound` enum.
- Test on both the oldest supported (1.21.4) and the newest Paper build before a release.