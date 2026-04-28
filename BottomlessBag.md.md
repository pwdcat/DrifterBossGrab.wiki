# Bottomless Bag

The Bottomless Bag allows Drifter to hold multiple objects at the same time.

![Multi-Object Storage Cycling](https://raw.githubusercontent.com/pwdcat/DrifterBossGrab/refs/heads/main/wiki/Resources/bottomless.gif)

## Mechanics

### Cycling
Use the mouse wheel or configured keybinds to cycle between stored objects. The selected object is shown in the main slot of the Carousel HUD (Need Carousel HUD on, too much of a bum to add vanilla hud support).

### Stock Refresh
Normally, Drifter gains 1 stock of her utility skill after a grab.
- **Stock Refresh Clamping**: Limits skill recharge to your remaining empty slots.
- **Successive Grab Refresh**: Gives you 1 stock back immediately after a successful grab if you are at 0 stocks.

## Configuration

| Setting | Default | Description |
| :--- | :--- | :--- |
| `EnableBottomlessBag` | `false` | Store multiple objects and cycle through them. |
| `AddedCapacity` | `0` | Flat extra bag capacity. Use `INF` for unlimited. |
| `EnableStockRefreshClamping` | `false` | Clamp stock refresh to empty slots. |
| `EnableSuccessiveGrabStockRefresh` | `false` | Refresh stock only after a successful grab at 0. |
| `CycleCooldown` | `0.2` | Cooldown between passenger cycles (seconds). |
| `PlayAnimationOnCycle` | `false` | Play grab animation when cycling. |
| `EnableMouseWheelScrolling` | `true` | Cycle passengers via mouse wheel. |
| `InverseMouseWheelScrolling` | `false` | Invert mouse wheel cycle direction. |
| `AutoPromoteMainSeat` | `false` | Auto-promote next object when main is removed. |
| `PrioritizeMainSeat` | `false` | New objects go to main seat first. |
