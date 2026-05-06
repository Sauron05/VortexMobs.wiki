# Installation and Version Matrix

This page maps each release artifact to the correct platform and runtime.

## Release artifacts

| Artifact | Platform | Minecraft line | Loader | Runtime Java | Notes |
| --- | --- | --- | --- | --- | --- |
| `VortexMobs-paper-folia-<version>.jar` | Paper, Folia | `1.21.x` | Server plugin | 21+ | Shared server implementation, Folia-aware scheduler handling |
| `VortexMobs-purpur-<version>.jar` | Purpur | `1.21.x` | Server plugin | 21+ | Same shared server implementation under Purpur naming |
| `VortexMobs-spigot-<version>.jar` | Spigot | `1.21.x` | Server plugin | 21+ | Same shared server implementation compiled against the Spigot API surface |
| `VortexMobs-fabric-1.21.x-<version>.jar` | Fabric | `1.21.11` line | Fabric Loader + Fabric API | 21+ | Yarn-mapped Fabric build |
| `VortexMobs-fabric-26.x-<version>.jar` | Fabric | `26.1.2` line | Fabric Loader + Fabric API | 25+ | Dedicated Fabric build for the `26.x` runtime line |

## Server installation

1. Stop the server.
2. Put the correct VortexMobs server jar into `plugins/`.
3. Start the server.
4. Wait for VortexMobs to generate `plugins/VortexMobs/`.
5. Run `/vortexmobs brain` to verify the install.

## Fabric installation

1. Stop the server.
2. Put the correct VortexMobs Fabric jar into `mods/`.
3. Make sure `fabric-api` is also installed.
4. Start the server.
5. Wait for `config/vortexmobs/` to be created.
6. Run `/vortexmobs brain` to verify the install.

## Required dependencies

### Server jar

No extra soft dependencies are required for the current feature set.

### Fabric jar

Required:

- Fabric Loader
- Fabric API

## What is actually shared and what is not

### Shared

These artifacts all use the same core learning model:

- `vortexmobs-core`
- persistent `ServerBrain`
- persistent `ServerGenome`
- `EncounterSample`
- `CombatSnapshot`
- `AdaptationPlan`

### Not shared one-to-one

The runtime glue is platform-specific:

- server jar uses Bukkit or Spigot compatible APIs plus Folia-safe reflection scheduling
- Fabric `1.21.x` uses Yarn-mapped Fabric APIs
- Fabric `26.x` uses the dedicated `26.1.2` runtime surface

That is why Fabric ships as two real jars while the server side ships as one shared implementation under multiple release names.

## Quick compatibility notes

- If you run Spigot, use the Spigot-named jar.
- If you run Purpur, use the Purpur-named jar.
- If you run Folia, use the Paper or Folia named jar and read the Folia notes in [[Troubleshooting]].
- If you run Fabric `26.x`, use Java 25.

## Release bundle

The build also produces:

- `VortexMobs-release-<version>.zip`

That zip contains:

- the README
- all release jars listed above

It is the easiest artifact to upload to GitHub Releases or distribute to testers.