# VortexMobs Wiki

VortexMobs is an adaptive mob AI plugin and mod set that learns from how your players actually win fights.

Instead of scaling mobs with flat health and damage multipliers, VortexMobs builds a persistent server brain. If your players rely on bows, kiting, focus fire, shields, burst damage, or high-ground abuse, tracked mobs start favoring counterplay that fits that local meta.

## Quick links

- [[Getting Started]]
- [[Installation and Version Matrix]]
- [[Commands and Permissions]]
- [[Configuration]]
- [[Adaptive Brain and Boss]]
- [[Files and Persistence]]
- [[API]]
- [[Developer and Build Guide]]
- [[Troubleshooting]]

## What VortexMobs actually does

- Tracks hostile encounters over time.
- Builds a persistent server identity using a generated server genome and combat telemetry.
- Raises threat and boss evolution based on real fight outcomes.
- Adapts movement, damage, follow range, leap behavior, target priorities, and boss abilities.
- Keeps the learning local to each server rather than using a universal preset.

## Current release matrix

VortexMobs currently ships five release artifacts:

- `VortexMobs-paper-folia-<version>.jar`
- `VortexMobs-purpur-<version>.jar`
- `VortexMobs-spigot-<version>.jar`
- `VortexMobs-fabric-1.21.x-<version>.jar`
- `VortexMobs-fabric-26.x-<version>.jar`

Important: the Paper, Purpur, Folia, and Spigot jars are the same shared server implementation under different release names. Fabric remains split into two real jars because the upstream Minecraft and Fabric APIs diverge between the `1.21.x` and `26.x` lines.

## Supported surfaces

- Server jar: Paper, Purpur, Folia, and Spigot on the current `1.21.x` server API target.
- Fabric `1.21.x`: dedicated Fabric jar for the `1.21.11` line.
- Fabric `26.x`: dedicated Fabric jar for the `26.1.2` line.

## Core concepts

### Server genome

Each server gets a generated ID and salt. That means the learning profile is persistent and unique to that server.

### Server brain

The server brain stores:

- encounter count
- player kills against tracked mobs
- ranged pressure
- melee pressure
- kiting pressure
- high-ground pressure
- shielding pressure
- focus-fire pressure
- burst pressure
- aggression
- boss evolution

### Adaptation plan

Every tracked mob tick produces an adaptation plan from the current combat snapshot and the stored brain state. That plan can change:

- movement speed
- attack damage
- knockback resistance
- follow range
- leap strength
- jump boost level
- target swap urgency
- pack focus behavior
- boss ability availability

## Recommended first read

If you are installing VortexMobs for the first time, start here:

1. [[Installation and Version Matrix]]
2. [[Getting Started]]
3. [[Commands and Permissions]]
4. [[Configuration]]

If you are integrating against the code or maintaining builds, start here:

1. [[API]]
2. [[Developer and Build Guide]]
3. [[Files and Persistence]]