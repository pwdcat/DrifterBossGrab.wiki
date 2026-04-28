# Teleporter

You can bag and carry the stage teleporter across stages if environment persistence is enabled and it's not blacklisted.

![Teleporter](https://raw.githubusercontent.com/pwdcat/DrifterBossGrab/refs/heads/main/wiki/Resources/teleporter.gif)

## Mechanics

Bringing the teleporter into a new stage results in the following behavior:
- The charge level resets to 0%.
- The teleporter summons a new stage boss and distributes rewards upon completion.
- Will carry over mountain shrine counters.

### Disabling
To prevent the teleporter from persisting without turning off all environment persistence, add `Teleporter` or `Teleporter1` to the `PersistenceBlacklist`.
