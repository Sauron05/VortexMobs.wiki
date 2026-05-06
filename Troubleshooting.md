# Troubleshooting

## The command does not exist

### Server jar

Check:

- the jar is in `plugins/`
- the server finished booting cleanly
- `plugins/VortexMobs/` exists
- you are using a server jar, not a Fabric jar

### Fabric jar

Check:

- the jar is in `mods/`
- Fabric Loader is installed
- Fabric API is installed
- you are using the correct Fabric jar for the server's Minecraft line

## The plugin loads but nothing seems smarter

VortexMobs learns from repeated combat, not a single test hit.

Check:

- fights are happening against tracked hostile types
- the tracked mobs are not blacklisted
- `adaptive-learning.enabled` is still true
- you have allowed enough encounters for the brain to accumulate meaningful pressure

Use:

```text
/vortexmobs brain
```

If the dominant signals still say the brain is profiling players, you likely need more actual combat data.

## The boss will not spawn

### Server jar

Check:

- `boss.enabled: true`
- you are running the command as a player, not console
- the selected `boss.entity-type` is a valid living entity

### Fabric jar

Check:

- you are running the command as a player
- the server is fully started
- the correct Fabric jar is installed for the server version

## The AI feels too aggressive too fast

Start by reducing pressure density rather than disabling learning entirely.

Good first adjustments:

- reduce `scan-radius`
- lower `max-tracked-mobs`
- disable or soften boss usage on survival worlds

## The AI feels too passive

Check:

- whether the server is mostly fighting non-whitelisted entities
- whether the brain was recently reset
- whether encounters are ending too rarely or too quickly to build a clear signal

## Folia behavior is different from Paper

That is expected in some areas.

The implementation intentionally avoids some nearby-entity scan behaviors in Folia-safe paths. On Folia you may see reduced target spreading and related coordination behaviors compared to non-Folia server jars.

## I changed config values and nothing happened

### Server jar

Run:

```text
/vortexmobs reload
```

### Fabric jar

Run:

```text
/vortexmobs reload
```

Also remember that the brain itself persists. Reloading config does not reset learned behavior.

## I want a totally fresh AI profile

Use:

```text
/vortexmobs resetbrain confirm
```

Or stop the server and delete `server-brain.json`.

## Fabric `26.x` does not start

Check:

- you are using the `VortexMobs-fabric-26.x-<version>.jar`
- your server is actually on the `26.x` line
- you are running the server on Java 25

## The wrong jar name is in my release folder

Use the root `jar/` folder as your release source of truth. That folder is built by `copyAllJars` and `zipRelease` and contains the final platform-named artifacts.

## Where to look for state

Server:

- `plugins/VortexMobs/config.yml`
- `plugins/VortexMobs/messages.yml`
- `plugins/VortexMobs/server-brain.json`

Fabric:

- `config/vortexmobs/fabric-runtime.json`
- `config/vortexmobs/server-brain.json`

## Debugging recommendations

- run `/vortexmobs brain` before and after controlled combat tests
- keep a copy of `server-brain.json` before resets
- enable server debug logging only when actively tuning behavior