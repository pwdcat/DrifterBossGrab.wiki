# Recovery

Recovery prevents bagged items from disappearing forever when thrown off the map.

![Out of Bounds](https://raw.githubusercontent.com/pwdcat/DrifterBossGrab/refs/heads/main/wiki/Resources/recovery.gif)

## Mechanics

If a bagged or thrown object falls into the abyss, the mod teleports it back onto the stage near the player.

### Enemy Recovery Modes
- **Kill**: Enemies take lethal damage (vanilla behavior).
- **Recover**: Teleports the enemy back to safety.

## Configuration

| Setting | Default | Description |
| :--- | :--- | :--- |
| `EnableRecoveryFeature` | `true` | Return bagged items that fall off the map. |
| `EnemyRecoveryMode` | `Recover` | What happens to bagged enemies (`Kill`, `Recover`). |
| `RecoverBaggedBosses` | `true` | Recover bagged bosses from the abyss. |
| `RecoverBaggedNPCs` | `true` | Recover bagged NPCs from the abyss. |
| `RecoverBaggedEnvironmentObjects` | `true` | Recover bagged environment objects from the abyss. |
| `RecoveryObjectBlacklist` | `""` | Objects to never recover. |
