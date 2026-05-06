# Developer and Build Guide

This page is for maintainers, contributors, and anyone packaging releases.

## Module layout

| Module | Purpose |
| --- | --- |
| `vortexmobs-core` | Shared adaptive learning engine and data model |
| `vortexmobs-server` | Shared server runtime for Paper, Purpur, Folia, and Spigot |
| `vortexmobs-fabric-1_21_11` | Fabric runtime for `1.21.11` |
| `vortexmobs-fabric-26_1_2` | Fabric runtime for `26.1.2` |

Note: the local directory for `vortexmobs-server` is still `vortexmobs-bukkit`, but the project is exposed in Gradle as `:vortexmobs-server`.

## Build tasks

From the workspace root:

### Full build

```text
gradlew.bat build
```

### Copy release jars into the root `jar/` folder

```text
gradlew.bat copyAllJars
```

### Build the release zip

```text
gradlew.bat zipRelease
```

## Output layout

Root release outputs:

- `jar/VortexMobs-paper-folia-<version>.jar`
- `jar/VortexMobs-purpur-<version>.jar`
- `jar/VortexMobs-spigot-<version>.jar`
- `jar/VortexMobs-fabric-1.21.x-<version>.jar`
- `jar/VortexMobs-fabric-26.x-<version>.jar`
- `jar/VortexMobs-release-<version>.zip`

Module-local outputs are also kept in each module's own `jar/` folder.

## Toolchains and runtimes

| Surface | Build target |
| --- | --- |
| Core | Java 21 |
| Server | Java 21 |
| Fabric `1.21.11` | Java 21 |
| Fabric `26.1.2` | Java 25 |

## Why the packaging is split this way

### Server side

The server implementation is compiled against the Spigot API surface, which makes it broadly safe for:

- Paper
- Purpur
- Spigot
- Folia

Folia-specific scheduling is handled reflectively rather than through a Folia-only compile target.

### Fabric side

Fabric cannot honestly use a single jar across the current `1.21.x` and `26.x` lines because the runtime and mappings diverge. That is why the build keeps two dedicated Fabric modules.

## Runtime hooks

### Server runtime

The server runtime is built around:

- plugin enable and disable lifecycle
- Bukkit listeners for spawn, damage, entity death, and player death
- scheduled per-entity adaptation ticks
- scheduled autosaves

### Fabric runtime

The Fabric runtime is built around:

- server started and stopping lifecycle events
- end-of-tick processing
- post-damage and post-death events
- command registration callback

## Persistence implementation

Both server and Fabric use Gson-backed repository classes to persist `ServerBrain` snapshots.

Server:

- `BukkitBrainRepository`

Fabric:

- `FabricBrainRepository`

## Release process

Recommended release flow:

1. Run `gradlew.bat build`.
2. Confirm `BUILD SUCCESSFUL`.
3. Check the root `jar/` folder.
4. Upload the five jars or the generated release zip.
5. Update the live GitHub wiki repository directly.

## Live wiki repository

The GitHub wiki repository for this project is:

```text
https://github.com/Sauron05/VortexMobs.wiki.git
```

This wiki is intended to live on GitHub rather than in the main project tree.