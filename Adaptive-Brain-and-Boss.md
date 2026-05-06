# Adaptive Brain and Boss

This page explains what VortexMobs learns and how that learning turns into mob behavior.

## The learning model

Every tracked encounter eventually produces an `EncounterSample`. That sample feeds the persistent `ServerBrain`.

The brain stores several long-lived pressure signals:

- ranged pressure
- melee pressure
- kiting pressure
- high-ground pressure
- shielding pressure
- focus-fire pressure
- burst pressure
- aggression
- boss evolution

These values decay over time, which prevents a single old meta from dominating forever.

## What counts as input

The system records things such as:

- whether a tracked mob died to projectile-heavy damage
- whether the attackers used ranged loadouts
- average fight distance
- vertical advantage over the mob
- number of unique attackers
- shield blocks against mob attacks
- burst damage profile
- how quickly players won
- whether the tracked mob killed any players

## Dominant signals

The current top-level summaries shown to admins are:

- `anti-archer gap closing`
- `high-ground punishment`
- `shield cracking`
- `focus-fire disruption`
- `burst survival`
- `raw aggression`

Only the strongest learned signals are shown in command output.

## Threat level

Threat level is a capped rolling value from `1.0` to `5.0`.

It is influenced by:

- encounter count
- ranged pressure
- kiting pressure
- high-ground pressure
- focus-fire pressure
- aggression

Threat level affects:

- follow range bonus
- boss health scaling
- how aggressively plans are biased

## Evolution stages

Boss evolution stage is computed from a combined score that includes:

- boss evolution signal
- encounter count
- player kills by tracked mobs

Current thresholds:

| Stage | Score threshold |
| --- | --- |
| 1 | below `4.0` |
| 2 | `4.0` or higher |
| 3 | `8.0` or higher |
| 4 | `13.0` or higher |
| 5 | `18.0` or higher |

## What an adaptation plan can change

For each tracked mob tick, VortexMobs calculates an `AdaptationPlan` from the current `CombatSnapshot` and the stored brain.

That plan can alter:

- movement speed
- attack damage
- knockback resistance
- follow range
- leap strength
- jump boost amplifier
- ranged punish chance
- pack focus bonus
- target swap urgency

## Combat snapshot inputs

The runtime plan uses a live snapshot that includes:

- distance to target
- vertical difference to target
- nearby allies
- nearby players
- whether the target is using ranged
- whether the target is blocking
- line of sight
- current target health ratio
- recent incoming damage

## Boss behavior

The adaptive boss is a special tracked entity with:

- persistent identity tag or marker
- elevated health floor
- boss bar on the server jar
- stage-driven ability unlocks

Default boss entity:

- `HUSK`

Default boss name:

- `Neural Sovereign`

## Boss abilities

### `PHASE_DASH`

Unlock condition:

- stage `2+`

Behavior:

- strong forward launch toward distant targets
- intended to punish kiting and ranged spacing

### `ROAR_DISRUPTION`

Unlock condition:

- stage `3+`
- strong pack-focus conditions

Behavior:

- nearby players receive slowness
- intended to punish stacked players

### `SUMMON_INTERCEPTORS`

Unlock condition:

- stage `4+`
- high ranged punish pressure
- boss summon toggle enabled

Behavior:

- summons support spiders and zombies near the boss

### `SHIELD_PUNISH`

Unlock condition:

- stage `3+`
- strong shield-break intent

Behavior:

- applies shield cooldown to blocking targets
- adds mining fatigue pressure

### `HUNTER_SURGE`

Unlock condition:

- stage `5`
- high gap-close urgency

Behavior:

- grants the boss temporary strength and resistance

## Platform behavior notes

### Server jar

The server implementation can use richer nearby-entity scans for:

- target spreading
- nearby ally counts
- nearby player counts
- lower-health target swaps
- roar area checks

### Folia

Some behavior is intentionally constrained in Folia-safe paths to avoid unsafe entity scanning patterns. That means some advanced nearby-entity coordination behaviors are reduced compared to non-Folia servers.

### Fabric

Fabric uses the same core learning model, but the exact runtime hooks are implemented through Fabric server lifecycle and combat events rather than Bukkit listeners.

## What the boss is for

The boss is not only a miniboss encounter. It is also the clearest visible expression of the current server meta.

Use it for:

- balance testing
- community event fights
- observing what the brain has learned
- validating whether your config changes made the system too passive or too aggressive