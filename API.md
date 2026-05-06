# API

This page documents the current extension surface honestly.

## Short version

VortexMobs does not currently expose a formal, stable plugin-facing API service for third-party Bukkit or Fabric addons.

What it does expose today is:

- a stable command and config surface for admins
- a source-level shared core engine in `vortexmobs-core`
- clear persistence objects and runtime entrypoints for maintainers and forks

If you are building against VortexMobs source, the useful API is in the core module. If you are looking for a guaranteed public plugin API, that does not exist yet in the current codebase.

## Supported source-level API surface

Core package:

- `com.sauron.vortexmobs.core`

Important types:

| Type | Purpose |
| --- | --- |
| `ServerGenome` | Unique identity seed for a server brain |
| `ServerBrain` | Persistent learning model and plan generator |
| `EncounterSample` | Aggregated summary of a completed fight |
| `CombatSnapshot` | Live tactical snapshot used to compute a plan |
| `AdaptationPlan` | Output describing how a mob should adapt right now |
| `MobArchetype` | Coarse role classification for tracked mobs |
| `BossAbility` | Boss-only unlocked behavior flags |

## `ServerGenome`

Use `ServerGenome` when you need a unique identity for a new brain.

Key methods:

- `ServerGenome.create()`
- `serverId()`
- `createdAtEpochMillis()`
- `salt()`

## `ServerBrain`

`ServerBrain` is the heart of the system.

Primary responsibilities:

- hold long-term pressure signals
- record completed encounter summaries
- compute threat level
- compute evolution stage
- summarize dominant learned counters
- generate an `AdaptationPlan`

Useful methods:

- `recordEncounter(EncounterSample sample)`
- `planFor(MobArchetype archetype, CombatSnapshot snapshot, boolean boss)`
- `reset()`
- `threatLevel()`
- `evolutionStage()`
- `dominantSignals()`
- `shortSummary()`

## `EncounterSample`

`EncounterSample` is built when a tracked fight finishes.

Important data fields include:

- archetype
- boss fight flag
- projectile or melee bias
- average distance
- vertical advantage
- attacker count
- player kills
- shield blocks
- burst damage ratio
- fight duration

Construction uses the builder:

```java
EncounterSample sample = EncounterSample.builder(MobArchetype.BRUTE)
        .bossFight(false)
        .killedByProjectile(true)
        .killerUsedRanged(true)
        .playerWonQuickly(true)
        .projectileDamageRatio(0.82D)
        .meleeDamageRatio(0.18D)
        .averageDistance(12.5D)
        .verticalAdvantage(2.0D)
        .uniqueAttackers(3)
        .playerKills(0)
        .shieldBlocks(1)
        .burstDamageRatio(0.34D)
        .damageToPlayers(8.0D)
        .fightDurationTicks(120L)
        .build();
```

## `CombatSnapshot`

`CombatSnapshot` is the live per-tick tactical context used to ask the brain for a plan.

Fields:

- distance to target
- vertical difference
- nearby allies
- nearby players
- ranged-usage flag
- blocking flag
- line-of-sight flag
- health ratio
- recent incoming damage

Example:

```java
CombatSnapshot snapshot = new CombatSnapshot(
        9.0D,
        1.5D,
        2,
        3,
        true,
        false,
        true,
        0.72D,
        0.0D
);
```

## `AdaptationPlan`

`AdaptationPlan` is the runtime output you consume after calling `planFor(...)`.

Example:

```java
ServerBrain brain = new ServerBrain(ServerGenome.create());
AdaptationPlan plan = brain.planFor(MobArchetype.BRUTE, snapshot, false);

double speed = plan.speedMultiplier();
double damage = plan.attackMultiplier();
double followRange = plan.followRangeBonus();
int jumpBoost = plan.jumpBoostAmplifier();
```

## Full minimal example

```java
ServerBrain brain = new ServerBrain(ServerGenome.create());

EncounterSample sample = EncounterSample.builder(MobArchetype.RANGER)
        .killedByProjectile(true)
        .killerUsedRanged(true)
        .playerWonQuickly(true)
        .projectileDamageRatio(0.75D)
        .meleeDamageRatio(0.25D)
        .averageDistance(14.0D)
        .verticalAdvantage(3.0D)
        .uniqueAttackers(2)
        .playerKills(0)
        .shieldBlocks(0)
        .burstDamageRatio(0.20D)
        .damageToPlayers(5.0D)
        .fightDurationTicks(100L)
        .build();

brain.recordEncounter(sample);

CombatSnapshot snapshot = new CombatSnapshot(
        10.0D,
        2.0D,
        1,
        2,
        true,
        false,
        true,
        0.85D,
        0.0D
);

AdaptationPlan plan = brain.planFor(MobArchetype.BRUTE, snapshot, false);
System.out.println(brain.shortSummary());
System.out.println(plan.bossAbilities());
```

## What is not stable yet

These packages should be treated as internal implementation details unless you are maintaining a fork:

- `com.sauron.vortexmobs.bukkit`
- `com.sauron.vortexmobs.fabric`

Reasons:

- no compatibility guarantee is declared for third-party binary consumers
- no service manager registration exists yet
- no Bukkit event API or Fabric callback wrapper is exported as a supported contract

## If you want a real plugin API later

The clean future path would be:

1. create a dedicated `vortexmobs-api` module
2. expose read-only brain snapshots and summaries
3. expose explicit reset and boss-spawn services
4. expose events for stage progression and encounter completion
5. keep platform runtimes internal behind that API

That would be the right way to support third-party integrations without forcing them to depend on internal runtime classes.