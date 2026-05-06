# Commands and Permissions

## Server commands

Main command:

```text
/vortexmobs
```

Aliases:

- `/vmobs`
- `/nmobs`
- `/neuralmobs`

### `/vortexmobs brain`

Shows:

- server DNA or ID
- current threat value
- current evolution stage
- dominant learned counters

Permission:

- `vortexmobs.use`

### `/vortexmobs spawnboss`

Spawns the adaptive boss at the player's position.

Permission:

- `vortexmobs.admin`

Notes:

- must be run by a player, not console
- boss spawn is blocked if `boss.enabled` is false in config

### `/vortexmobs resetbrain confirm`

Resets the learned server brain and immediately saves the fresh state.

Permission:

- `vortexmobs.admin`

Safety behavior:

- reset requires the literal `confirm` argument

### `/vortexmobs reload`

Reloads config and messages.

Permission:

- `vortexmobs.admin`

## Server permissions

| Permission | Default | Purpose |
| --- | --- | --- |
| `vortexmobs.use` | true | View brain state and learned counters |
| `vortexmobs.admin` | op | Spawn the boss, reload, and reset the learning profile |

## Fabric commands

Main command:

```text
/vortexmobs
```

### `/vortexmobs brain`

Shows the short runtime summary and dominant counters.

### `/vortexmobs spawnboss`

Spawns the adaptive boss at the player's position.

### `/vortexmobs resetbrain confirm`

Resets the learned brain and saves it immediately.

### `/vortexmobs reload`

Reloads the Fabric runtime config from disk and writes normalized values back out.

## Fabric command access note

The current Fabric command registration does not define an explicit permission predicate in code.

That means command access is controlled by your server's command permission environment rather than by a built-in VortexMobs permission layer. If you need stricter command access on Fabric, gate it through your server command stack or patch the command registration.

## Example moderation flow

Typical admin workflow:

1. Run `/vortexmobs brain` to inspect current learning.
2. Spawn the boss with `/vortexmobs spawnboss`.
3. Watch how players beat it.
4. Re-check `/vortexmobs brain` after multiple fights.
5. If the test environment is dirty, use `/vortexmobs resetbrain confirm`.