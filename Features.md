# Features & Mechanics Guide

## Bottomless Bag
The Bottomless Bag feature allows you to manage multiple collected objects, removing the restriction of a single passenger.

- **Cycling**: Use your Mouse Wheel (or established `ScrollBagUp`/`ScrollBagDown` binds) to cycle between the entities currently in your bag.
- **Capacity Scaling**: Your maximum bag capacity scales depending on the number of `Repossess` (utility stocks).
- **Auto-Promotion**: When the entity in the 'Main Seat' is destroyed or removed, the bag automatically promotes the next object.
- **Clamping**: A stock refresh clamp prevents your stored entity counts from being greater than your utility stocks.
- **Carousel**: The Carousel UI tracks your bagged objects.

## Persistence
The Persistence system enables carrying grabbed objects across stage transitions.

- **Stage Transfers**: Any object(s) inside the bag when a stage transition occurs will carry over to the next map.
- **Respawn**: When your character loads into the new stage (after a configurable delay), the objects will automatically position next to you.
- **Auto-Grab**: The system triggers on respawn, automatically grabbing the objects.

## Mass Calculation & Balance system
The balance system restricts you based on mass rather than just slot counts.

- **Mass vs Capacity**: Exceeding the total Mass Capacity triggers the Overencumbrance system, applying movement speed penalties.
- **Movespeed Penalties**: A formula that calculates your movement speed penalty based on mass ratio. 
- **Overencumbrance UI**: The Capacity UI tracks the mass ratio.

## Component Toggler / Chooser
The Component Chooser (via Risk of Options) helps you selectively toggle which components make an object grabbable in-game.

- **Sorting Options**: You can sort the available components in the current scene either by **Frequency** (how many times they appear) or by **Proximity** (how close they are to your character).
- **In-Game Toggling**: Pick and choose what object types the Drifter can grab without needing to manually type component names into your configuration file. (Kind of beta feature for now)

## Formulas & Custom Scaling

### Supported Functions
Formulas use standard mathematical operators (`+`, `-`, `*`, `/`, `%`, `^`) and support the following functions:
- **`floor(x)`** / **`ceil(x)`** / **`round(x)`**: Standard rounding operations.
- **`min(x, y)`** / **`max(x, y)`**: Returns the smaller or larger of two values.
- **`clamp(x, min, max)`**: Restricts a value between a minimum and maximum.
- **`abs(x)`**: Absolute positive value.
- **`sqrt(x)`**: Square root.
- **`log(x)`** / **`ln(x)`**: Base-10 and natural logarithms.
- **`sin(x)`** / **`cos(x)`**: Trigonometric functions.
- **`pow(x, y)`**: Exponential power (equivalent to `x^y`).
- Constants: **`pi`**, **`e`**, **`INF`**

### Available Variables & Syntax

#### 1. Slot Scaling & Mass Capacity Formula
* **`H`**: Maximum Health
* **`L`**: Current Level
* **`C`**: Current capacity
* **`MC`**: Maximum mass cap limit, in the config
* **`S`**: Current stage number
* *Syntax Example:* `floor(H/420) + 67` (Grants +1 slot per 420 health, plus 67 slots)

#### 2. Movespeed Penalty Formula
* **`T`**: Total current Mass held within the bag
* **`M`**: Total Mass Capacity limit of the bag
* **`C`**: Total Slot Capacity limit 
* **`H`**: Maximum Health
* **`L`**: Current Level 
* **`MC`**: Hard maximum mass cap limit
* **`S`**: Current stage number
* *Syntax Example:* `clamp((T/M) * 0.5, 0, 0.8)` (Up to a 50% movement penalty as mass reaches capacity aka 1.0 ratio, hard-capped at 80% penalty)

#### 3. Flag Multipliers / Tag Scaling
* **`H`**: Maximum Health (Scaled dynamically over time)
* **`BH`**: Base Maximum Health (Unscaled, raw starting health)
* **`B`**: Base mass of the entity
* **`L`**: Current Level
* **`S`**: Current stage number
* *Syntax Example:* `H/max(B,1)` (Converts the entity's scaled maximum health directly into Mass, ensuring a minimum baseline value of 1)
