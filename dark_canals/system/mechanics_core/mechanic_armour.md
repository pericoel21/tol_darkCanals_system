---
tags:
  - combat
  - core
  - mechanic
aliases:
  - Armour
connections:
  - "[[mechanic_armour_donning|Donning Armour]]"
  - "[[mechanic_armour_cost|Armour Cost]]"
  - "[[mechanic_armourRepair|Repairing Armour]]"
description: Armour protects a specific part of the body, and it can be layered
---
# `= this.file.aliases[0]`
> `= this.description`.

Armour has a level, from 1 to 4, which corresponds with a [[mechanic_injury|Level of Injury]]
.
## Using Armour
When a character receives an [[mechanic_injury|Injury]] on a [[combat_hitLocations|Hit Location]] which is protected by armour, compare the armour level to the [[mechanic_injury|Injury Level]]:
- If the Armour Level is greater, the [[mechanic_injury|Injury]] is disregarded.
- Else, the [[mechanic_injury|Level of the Injury]] that the character receives is how much the [[mechanic_injury|Injury Level]] exceeds the Armour Level (`Injury Level - Armour Level`).

### Armour damage
> See [[mechanic_armourRepair|Repairing Armour]]
- [[weapon|Weapons]] might have traits which damage a specific type of [[mechanic_armour|Armour]].
- Damage to [[mechanic_armour|Armour]] only happens on an attack which generates an [[mechanic_injury|Injury]] (so, when it equals or exceeds the Armor Level).
- Only the outermost, un-damaged armour can be damaged.
- Once the armour is damaged, it no longer provides benefits.

### Stealth in Armour
> See [[stealth|Stealth]]

Any mail or plate armour makes [[skill_mobility|MOBILITY]] checks `HARDER` when the objective is to do stuff quietly.

## Tracking Armour
- Outline the corresponding box for the level of the armour, when equipping that armour.
- Cross the box for that armour's level once the armor becomes damaged.
