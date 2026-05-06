# Files and Persistence

VortexMobs stores both configuration and learned combat state on disk.

## Server jar files

Location:

- `plugins/VortexMobs/`

Files:

- `config.yml`
- `messages.yml`
- `server-brain.json`

## Fabric jar files

Location:

- `config/vortexmobs/`

Files:

- `fabric-runtime.json`
- `server-brain.json`

## What `server-brain.json` contains

The brain file persists the long-term learning model.

It includes:

- data version
- server ID
- creation timestamp
- salt
- encounter count
- player kill count
- every tracked pressure signal
- last updated timestamp

This file is the reason each server develops its own AI profile over time.

## When the brain is saved

### Server jar

The brain is saved:

- on startup if a new profile is created
- on autosave interval
- when tracked encounters end and the brain updates
- on disable
- after `/vortexmobs resetbrain confirm`

### Fabric jar

The brain is saved:

- on startup if a new profile is created
- on autosave interval
- after tracked encounters end
- on server stopping
- after `/vortexmobs resetbrain confirm`

## Safe reset methods

Preferred reset method:

```text
/vortexmobs resetbrain confirm
```

Manual reset method:

1. Stop the server.
2. Delete `server-brain.json`.
3. Start the server again.

Manual deletion works, but the command is safer and clearer for admins.

## What is not persisted

Transient per-entity runtime state is not kept forever. Things like current tracked entity tick cooldowns or live damage sampling only exist while that entity is active.

What persists long term is the aggregate server learning profile, not every single fight object.

## Backups

If you care about preserving a server's combat identity across wipes, back up:

- server `server-brain.json`
- Fabric `server-brain.json`
- config files if you have tuned them heavily

## Migration expectations

The current data format is versioned and designed to support additive upgrades. That means future releases can extend the file format while preserving the existing server identity whenever the implementation stays compatible.

## Admin recommendations

- Back up the brain file before major combat balance tests.
- Reset the brain only on purpose, not as routine maintenance.
- If behavior seems wrong after heavy config changes, keep the brain file but restore config defaults first.