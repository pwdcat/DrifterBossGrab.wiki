# Persistence

Persistence saves your bagged objects across stage transitions.

![Object Persistence Across Stages](https://raw.githubusercontent.com/pwdcat/DrifterBossGrab/refs/heads/main/wiki/Resources/persistence.gif)

## Mechanics

When moving to a new stage, the mod saves the objects inside your bag.

- **ProperSave Support**: Your bag contents are saved alongside your run data if the ProperSave mod is installed.
- **Auto-Grab**: Automatically places persisted objects back into your bag upon spawning.

## Configuration

| Setting | Default | Description |
| :--- | :--- | :--- |
| `EnableObjectPersistence` | `false` | Save and restore bagged objects across stages. |
| `EnableAutoGrab` | `false` | Auto-grab persisted objects on stage start. |
| `PersistBaggedBosses` | `true` | Allow bosses to persist across stages. |
| `PersistBaggedNPCs` | `true` | Allow NPCs to persist across stages. |
| `PersistBaggedEnvironmentObjects` | `true` | Allow environment objects to persist across stages. |
| `PersistenceBlacklist` | `""` | Objects to never persist. |
| `AutoGrabDelay` | `1.0` | Delay before auto-grabbing persisted objects (seconds). |
