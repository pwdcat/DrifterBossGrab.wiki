# DrifterBossGrab Configuration

This document lists all available configurable options that can be adjusted in the mod's configuration file (`BepInEx/config/pwdcat.DrifterBossGrab.cfg`) or visually via **[Risk of Options](https://thunderstore.io/c/riskofrain2/p/Rune580/Risk_Of_Options/)**.

## General
- **EnableBossGrabbing** (`true`/`false`): Enable grabbing of boss enemies.
- **EnableNPCGrabbing** (`true`/`false`): Enable grabbing of NPCs with the ungrabbable flag.
- **EnableEnvironmentGrabbing** (`true`/`false`): Enable grabbing of environment objects like teleporters, chests, and shrines.
- **EnableLockedObjectGrabbing** (`true`/`false`): Enable grabbing of locked objects.
- **ProjectileGrabbingMode** (`None`/`SurvivorOnly`/`AllProjectiles`): Determine what projectiles can be grabbed.
- **Blacklist**: Comma-separated list of body and projectile names to never grab. Automatically handles internal `(Clone)` suffixes.
- **RecoveryObjectBlacklist**: Comma-separated list of object names to never recover from the abyss.
- **GrabbableComponentTypes**: Comma-separated list of component type names that make objects grabbable (e.g., `PurchaseInteraction`).
- **GrabbableKeywordBlacklist**: Comma-separated list of keywords that make objects NOT grabbable if found in their name (e.g., `Master`).
- **ComponentChooserSortMode** (`ByFrequency`/`ByProximity`): How to sort the components when clicking the Component Chooser UI in Risk of Options.
- **EnableDebugLogs** (`true`/`false`): Enable developer debug logging.
- **EnableComponentAnalysisLogs** (`true`/`false`): Enable scanning of all objects in the current scene to log component types.
- **EnableConfigSync** (`true`/`false`): Enable synchronization of configuration settings from the host to new clients.
- **SelectedPreset** (`Vanilla`/`Intended`/`Default`/`Balance`/`Custom`): Pre-defined configuration toggles.

## Bottomless Bag
- **EnableBottomlessBag** (`true`/`false`): Allows the scroll wheel/buttons to cycle through stored passengers. Bag capacity scales with the number of repossesses.
- **AddedCapacity**: Added capacity for the bottomless bag. Use `INF` for infinity.
- **EnableStockRefreshClamping** (`true`/`false`): When enabled, Repossess stock refresh is clamped to max stocks minus the number of bagged items.
- **CycleCooldown**: Cooldown between passenger cycles in seconds to prevent spamming.
- **PlayAnimationOnCycle** (`true`/`false`): When enabled, plays the bag grab animation when cycling to a new passenger.
- **EnableMouseWheelScrolling** (`true`/`false`): Enable mouse wheel scrolling for cycling passengers.
- **InverseMouseWheelScrolling** (`true`/`false`): Invert the mouse wheel scrolling direction.
- **AutoPromoteMainSeat** (`true`/`false`): Automatically promote the next object in the bag to the main seat when the current main object is destroyed or removed.
- **PrioritizeMainSeat** (`true`/`false`): Newly grabbed objects are placed in the main seat first instead of additional seats.

## Persistence
- **EnableObjectPersistence** (`true`/`false`): Enable persistence of grabbed objects across stage transitions.
- **EnableAutoGrab** (`true`/`false`): Automatically re-grab persisted objects on Drifter respawn at the start of the next stage.
- **PersistBaggedBosses** (`true`/`false`): Allow persistence of bagged boss enemies.
- **PersistBaggedNPCs** (`true`/`false`): Allow persistence of bagged NPCs.
- **PersistBaggedEnvironmentObjects** (`true`/`false`): Allow persistence of bagged environment objects.
- **PersistenceBlacklist**: Comma-separated list of object names to never persist between stages.
- **AutoGrabDelay**: Delay before auto-grabbing persisted objects on stage start (seconds).

## HUD
- **EnableCarouselHUD** (`true`/`false`): Enable the custom Carousel HUD for the Drifter's bag (Auto-enabled when Bottomless Bag is on).
- **CarouselSpacing**: Vertical spacing for carousel items.
- **CarouselAnimationDuration**: Duration of carousel transition animations.

### Slot UI Controls
- Toggle specific sub-elements for the **Center Slot** or **Side Slots**: `ShowIcon`, `ShowWeightIcon`, `ShowName`, `ShowHealthBar`, `ShowSlotNumber`.
- Customize layout using `PositionX`, `PositionY`, `Scale`, and `Opacity` for both slot types.

### Bag Info UI
- **EnableBaggedObjectInfo** (`true`/`false`): Enable the Bagged Object Info stats panel on the Scoreboard (Tab menu).
- **BaggedObjectInfo[X,Y,Scale,Color]**: Custom offsets, scaling, and text coloring for the information panel.

### Visual Styling
- **UseNewWeightIcon** (`true`/`false`): Uses the new custom weight icon instead of the vanilla icon.
- **WeightDisplayMode** (`None`/`Multiplier`/`Pounds`/`KiloGrams`): Mode for displaying weight values.
- **ScaleWeightColor** (`true`/`false`): Scale the weight icon color based on capacity usage.
- **ShowTotalMassOnWeightIcon** (`true`/`false`): Show total bag mass on the center slot weight icon instead of the single object's mass.
- **EnableDamagePreview** (`true`/`false`): Show a damage preview overlay on bagged object health bars before slams.
- **DamagePreviewColor**: RGBA color for the damage preview overlay.
- **EnableMassCapacityUI** (`true`/`false`): Enable the Mass Capacity UI for displaying bag capacity.
- **EnableSeparators** (`true`/`false`): Enable separators on the Mass Capacity UI fill bar.
- **EnableGradient** (`true`/`false`): Enable color gradients across Mass Capacity and Overencumbrance intervals, using `Start`, `Mid`, and `End` RGBA values.

## Balance
- **EnableBalance** (`true`/`false`): Enable balance features (capacity scaling, mass bonus, overencumbrance logic).
- **AoEDamageDistribution** (`None`/`Full`/`Split`): Mode for AoE slam damage calculation.
- **BreakoutTimeMultiplier**: Multiplier for how long bagged enemies take to break out.
- **MaxSmacks** (1-100): Maximum number of hits before bagged enemies break out.
- **BagScaleCap**: Hard limit on bag size this is NOT capacity. Use `INF` for infinity.
- **MassCap**: Hard limit on mass per entity. Use `INF` to remove.

### Mathematics & State Tracking
- **StateCalculationMode** (`Current`/`All`): Whether Drifter's mass stats reflect just the current object or everything in the bag.
- **OverencumbranceMax**: Maximum allowed for overencumbrance.
- **SlotScalingFormula**: Formula to compute Drifter's extra capacity slots derived from utility stocks or character stats.
- **MassCapacityFormula**: Formula computing Drifter's maximum bag mass limit.
- **MovespeedPenaltyFormula**: Formula restricting character speed based on current fill ratio.

### Flag Multipliers
Each entity tag (Elite, Boss, Champion, Player, Minion, Drone, Mechanical, Void, All) have their own mass multiplier formula based on gameplay progression (Levels, Stage) or Base/Scaled Health.
