---
title: 'Sight Check System'
permalink: /Sight_Check_System/
tags: [AI, EXE]
---

`fox::gs::SightCheckSystem` is the engine service that answers "who can see what". 
´

## Observers and targets

* A **target** is something that can be seen. It registers one or more world positions (points), which sight checks are made against.
* An **observer** is something that looks. It registers one or more sight forms (ranges and angles) and gets a callback.

A game object type registers its sets once, sized for its maximum instance count. The room is therefore used up as soon as those objects initialize, even when none are active.

## Limits

The arrays are built into the system object, so the limits are fixed.

| Resource | Limit |
|---|---|
| Target points (all target sets together) | 1280 (`0x500`) |
| Targets | 1024 (`0x400`) |
| Target sets | 32 |
| Observer sets | 32 |

`SightCheckSystemImpl::CreateSightTargetSet` (`0x14051BD70`) takes `count` targets with `n` points each and reserves `count * n` points. 

It returns **null** when any target limit would be exceeded, resulting in a crash.


### Example Values

From a crash dump taken in Afghanistan free roam. 

| Type | Target points |
|---|---|
| Soldier (330 targets, 2 points each) | 660 |
| Permanent gimmicks | 172 |
| Vehicles | 46 |
| Decoys | 32 |
| Corpses | 12 |
| Birds | 10 |


## Target sets and the search system

Each sight target set is tied to a searchable set of the search system (`SearchSystem`), a spatial index holding each object's centre, extent, category and attribute. Both sets must have the same count. The sight check queries the searchable set first, then tests the target points.

## Filtering by category and attribute

A sight range holds distance and angle limits, a category bit mask, and a 16-bit attribute mask for each category (`0` means any). SetSightRange stores them.

The comparison is made in `SightCheckSystemImpl::CheckWithSightChecker (0x14051A300)`, and again in `CheckWithSightCheckerIndex (0x14051B0F0)`. 

A range accepts an object only if both of these hold:

   - (categoryMask & (1 << category)) != 0
   - (attributeMask[category] == 0) || ((attribute & attributeMask[category]) != 0)

So one shared bit is enough, and a mask of 0 accepts any attribute. 
Distance and angle are tested after these two.



## Attributes

The attribute is a 16-bit field stored **per instance** (searchable record `+0x1e`). It changes with the object's state. Bits mean different things in different categories and an observer has one mask per category.

### Example
The player has two forms: the marking form (`SightManagerImpl::UpdateMarkerParam`, `0x141281DF0`) and the espionage form, used to pick what the Int-Scope can tell you about (`UpdateEspionageParam`).

| Category | Marking form | Espionage form |
|---|---|---|
| 0 | `0x0008` | not looked at |
| 1 | `0x1000` | `0x4000` |
| 2 | `0x1008` | `0x0800` |
| 3 | `0x0080` | `0x0100` |
| 4 | `0x0010` | `0x0020` |
| 5 | `0x0008` | `0x0010` |
| 6 | `0x0002` | `0x0004` |

For example, in category 6 the marking form asks for bit 0x0002 and the espionage form for bit 0x0004. An attribute of 4 (binary 0100) has only the espionage bit, so the object passes the espionage mask and fails the marking mask. An attribute of 6 (binary 0110) has both bits and passes both. Passing a mask is not enough on its own: distance, angle and line checks still apply.

## Categories

The following table is unfinished and created with the example sets found in the above mentioned crash dump in Afghanistan free roam. 
Type names are from [GameObject types](/GameObjectTypes/).

| Category | Types seen | Inferred Category |
|---|---|---|
| 0 | Player2, CBox | Player |
| 1 | Soldier2, Corpse | other humans |
| 2 | none in this dump | unknown |
| 3 | CritterBird, Goat | animals |
| 4 | none in this dump | unknown |
| 5 | Vehicle, Heli2, EnemyHeli, CommonWalkerGear2 | vehicles |
| 6 | NoticeObject, ObstructionSystem, DecoySystem, Fulton, SupplyCbox, Searchlight, FultonableContainer, Garbagebox, ImportantBreakable, GatlingGun, Mortar, Machinegun, Toilet, IrSensor | objects |


### Values seen

| Type | Category | Attribute values (instances) |
|---|---|---|
| Soldier2 | 1 | `0x4001` (297), `0xD981` (7), `0` (26) |
| Corpse | 1 | `0` |
| CritterBird | 3 | `0x180` (6), `0` (4) |
| Vehicle | 5 | `0x1C1`, `0xC1`, `0x5C1`, `0x441`, `0x1D9`, `0` |
| CommonWalkerGear2 | 5 | `0x1E2`, `0x462`, `0x2` |
| EnemyHeli | 5 | `0x67C` (3), `4` (2) |
| FultonableContainer, GatlingGun, Mortar, Machinegun | 6 | `6` |
| Searchlight, Garbagebox, ImportantBreakable, Toilet, IrSensor | 6 | `4` |
| DecoySystem | 6 | `0x122` (4), `0` (12) |

Soldiers with `0xD981` pass the marking mask and those with `0x4001` do not. So `0xD981` is read here as a soldier present in the world. `0x4001` still passes the espionage mask.

## Marking

The player is an observer like any other, and binocular or scope marking starts from this system. See [Marker](/Marker/).


