# Getting Started

This page is for server owners and pack authors who want VortexMobs running quickly without reading the full wiki first.

## 1. Pick the correct jar

Choose exactly one of these:

- `VortexMobs-paper-folia-<version>.jar` for Paper or Folia
- `VortexMobs-purpur-<version>.jar` for Purpur
- `VortexMobs-spigot-<version>.jar` for Spigot
- `VortexMobs-fabric-1.21.x-<version>.jar` for Fabric `1.21.x`
- `VortexMobs-fabric-26.x-<version>.jar` for Fabric `26.x`

Do not mix server jars and Fabric jars.

## 2. Install it

### Paper, Purpur, Folia, Spigot

1. Stop the server.
2. Put the selected jar into the `plugins/` folder.
3. Start the server once.
4. Confirm that `plugins/VortexMobs/` is created.

### Fabric

1. Stop the server.
2. Put the selected VortexMobs jar into the `mods/` folder.
3. Make sure Fabric Loader and Fabric API are installed.
4. Start the server once.
5. Confirm that `config/vortexmobs/` is created.

## 3. Let it generate its files

On first boot, VortexMobs creates its runtime files automatically.

### Server jar

- `plugins/VortexMobs/config.yml`
- `plugins/VortexMobs/messages.yml`
- `plugins/VortexMobs/server-brain.json`

### Fabric jar

- `config/vortexmobs/fabric-runtime.json`
- `config/vortexmobs/server-brain.json`

## 4. Verify the plugin is active

### Server jar

Run:

```text
/vortexmobs brain
```

Expected result: a threat value, stage value, and a short dominant-signal summary.

### Fabric jar

Run:

```text
/vortexmobs brain
```

Expected result: a short runtime summary plus dominant counters.

## 5. Test the adaptive boss

Use:

```text
/vortexmobs spawnboss
```

This spawns the adaptive boss, `Neural Sovereign`, at your current position.

## 6. Watch what it learns

VortexMobs learns from repeated fights. The fastest way to see it change is to run several controlled encounters while leaning into one tactic:

- fight mostly with bows to push anti-archer and gap-closing behavior
- abuse high ground to push anti-tower pressure
- stack players on one target to push focus-fire disruption
- block often with shields to push shield punishment

Then run `/vortexmobs brain` again and watch the dominant counters change.

## 7. Tune only after first observation

Recommended rollout:

1. Start with defaults.
2. Run the plugin in real combat for a few sessions.
3. Review `/vortexmobs brain` output.
4. Increase or decrease scan radius, update interval, and boss settings only after observing real behavior.

## 8. Reset the brain if you need a fresh profile

### Server jar

```text
/vortexmobs resetbrain confirm
```

### Fabric jar

```text
/vortexmobs resetbrain confirm
```

This wipes the learned profile and starts the server on a fresh combat identity.

## Safe first-production defaults

If you are nervous about dropping it into an existing survival server, keep these settings on the default side first:

- `adaptive-learning.enabled: true`
- `auto-track-hostile-spawns: true`
- `auto-track-existing-on-enable: true`
- `announce-stage-upgrades: true`
- boss enabled with default health

Then scale upward once you see how your playerbase reacts.