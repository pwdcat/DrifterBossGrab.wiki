# HUD

## UI Elements

| UI Element | Description | Preview |
| :--- | :--- | :--- |
| **Carousel HUD** | A vertical scrolling list showing the contents of the bag. | ![Carousel](https://raw.githubusercontent.com/pwdcat/DrifterBossGrab/refs/heads/main/wiki/Resources/carousel.png) |
| **Mass Capacity Bar** | Fills up as you add mass to the bag. Changes color based on capacity. | ![Capacity](https://raw.githubusercontent.com/pwdcat/DrifterBossGrab/refs/heads/main/wiki/Resources/CapacityUI.png) |
| **Stats Panel** | Displays detailed weight, stats, and scaling metrics for all carried objects directly on the Info Screen (`TAB`). | ![Info Screen](https://raw.githubusercontent.com/pwdcat/DrifterBossGrab/refs/heads/main/wiki/Resources/StatsPanel.png) |

## Configuration

### Carousel Offsets

| Setting | Default | Description |
| :--- | :--- | :--- |
| `EnableCarouselHUD` | `false` | Enable the custom Carousel HUD. |
| `CarouselSpacing` | `45.0` | Vertical spacing for items. |
| `CarouselAnimationDuration` | `0.4` | Transition speed for slots. |
| `CenterSlotX` / `Y` | `25` / `50` | X and Y position for center slot. |
| `SideSlotX` / `Y` | `20` / `5` | X and Y position for side slots. |

### Displays

| Setting | Default | Description |
| :--- | :--- | :--- |
| `EnableBaggedObjectInfo` | `false` | Enable stats panel on Info Screen (Tab). |
| `EnableDamagePreview` | `false` | Show predicted slam damage. |
| `WeightDisplayMode` | `Multiplier` | Format (`None`, `Multiplier`, `Pounds`, `KiloGrams`). |
| `EnableMassCapacityUI` | `false` | Enable visual capacity bar. |
