# Configuration

VortexMobs uses different config formats depending on platform.

## Server config files

Location:

- `plugins/VortexMobs/config.yml`
- `plugins/VortexMobs/messages.yml`

## Fabric config file

Location:

- `config/vortexmobs/fabric-runtime.json`

## Server `config.yml`

### `adaptive-learning`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Master switch for adaptive behavior |
| `auto-track-hostile-spawns` | `true` | Automatically start tracking new hostile spawns |
| `auto-track-existing-on-enable` | `true` | Scan loaded worlds on startup and begin tracking existing eligible hostiles |
| `update-interval-ticks` | `10` | How often tracked mobs recalculate their plan |
| `save-interval-ticks` | `2400` | How often the persistent server brain is autosaved |
| `max-tracked-mobs` | `500` | Upper limit for non-boss tracked mobs |
| `scan-radius` | `14.0` | Nearby combat radius used for tracking and some targeting logic |
| `announce-stage-upgrades` | `true` | Broadcast stage increases when the brain evolves |

### `tracked-mobs`

| Key | Default | Meaning |
| --- | --- | --- |
| `entity-whitelist` | several hostiles | Allowed tracked mob types |
| `entity-blacklist` | `ENDER_DRAGON`, `WITHER` | Explicit exclusions |

Default whitelist:

- `ZOMBIE`
- `HUSK`
- `DROWNED`
- `SKELETON`
- `STRAY`
- `SPIDER`
- `CAVE_SPIDER`
- `PILLAGER`
- `ZOMBIFIED_PIGLIN`
- `MAGMA_CUBE`
- `SLIME`

### `boss`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Enables manual boss spawning |
| `name` | `&4&lNeural Sovereign` | Boss display name |
| `entity-type` | `HUSK` | Entity type used for the adaptive boss |
| `base-health` | `300.0` | Boss starting health floor |
| `acquire-range` | `28.0` | Target search radius for the boss |
| `bar-color` | `RED` | Bukkit boss bar color |
| `summon-minions` | `true` | Enables the boss interceptor summon ability |

### `debug`

| Key | Default | Meaning |
| --- | --- | --- |
| `log-adaptations` | `false` | Logs tracked archetypes and other debug messages |

## Server `messages.yml`

The server jar externalizes player-facing text into `messages.yml`.

Important keys:

- `prefix`
- `brain-header`
- `brain-signals`
- `brain-empty`
- `boss-spawned`
- `brain-reset`
- `reload-complete`
- `no-console-boss`
- `reset-confirm`
- `stage-up`
- `no-permission`
- `usage`

Color formatting uses `&` color codes.

## Fabric `fabric-runtime.json`

| Key | Default | Meaning |
| --- | --- | --- |
| `updateIntervalTicks` | `10` | How often tracked mobs update |
| `saveIntervalTicks` | `2400` | Autosave interval for the server brain |
| `maxTrackedMobs` | `400` | Upper limit for non-boss tracked mobs |
| `scanRadius` | `16.0` | Horizontal scan radius |
| `verticalScanRadius` | `8.0` | Vertical scan radius |
| `bossBaseHealth` | `300.0` | Boss base health floor |
| `bossAcquireRange` | `28.0` | Target acquisition range |
| `summonMinions` | `true` | Enables interceptor summons |
| `announceStageUpgrades` | `true` | Broadcast stage progression |
| `debugLogging` | `false` | Enables debug logging |

## Normalization rules

VortexMobs clamps several values to minimum safe ranges when loading config.

### Server jar

- `update-interval-ticks` minimum `5`
- `save-interval-ticks` minimum `200`
- `max-tracked-mobs` minimum `50`
- `scan-radius` minimum `6.0`
- `boss.base-health` minimum `100.0`
- `boss.acquire-range` minimum `10.0`

### Fabric jar

- `updateIntervalTicks` minimum `5`
- `saveIntervalTicks` minimum `200`
- `maxTrackedMobs` minimum `50`
- `scanRadius` minimum `8.0`
- `verticalScanRadius` minimum `4.0`
- `bossBaseHealth` minimum `100.0`
- `bossAcquireRange` minimum `12.0`

## Recommended tuning patterns

### For a harder PvE server

- keep `announce-stage-upgrades: true`
- keep `summon-minions: true`
- raise boss health carefully
- keep update interval low enough to feel reactive

### For a lighter survival server

- lower `max-tracked-mobs`
- reduce `scan-radius`
- keep boss enabled but spawn it manually only

### For debugging and balance testing

- enable `debug.log-adaptations` on the server jar
- use `/vortexmobs brain` before and after controlled fights

## Editing advice

- Change one cluster of settings at a time.
- Let the server run enough combat before judging the results.
- Reset the brain only when you want a clean slate, not as part of normal tuning.