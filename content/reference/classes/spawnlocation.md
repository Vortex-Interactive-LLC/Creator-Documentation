---
title: SpawnLocation
description: A part that characters spawn on.
---
<!-- 
SpawnLocation
Revision 1
Written by KingTasaz on August 28th, 2026
-->

## Summary

A `SpawnLocation` is a [`Part`](./part.md) that player characters spawn on top of. When a character spawns, Vortex picks one enabled `SpawnLocation` in the `Workspace` that serves the player, at random. A neutral spawn serves everyone. A spawn that is not neutral serves only players on a [`Team`](./team.md) with the same `TeamColor`. When no spawn serves the player, any enabled spawn is used. With none, characters spawn at `0, 0, 0`.

```luau
local spawn = Instance.new("SpawnLocation")
spawn.Size = Vector3.new(6, 1, 6)
spawn.Position = Vector3.new(0, 5, 0)
spawn.Duration = 0
spawn.Parent = workspace
```

## Properties

- `Enabled` - `boolean`, whether characters can spawn here. Defaults to `true`;
- `Duration` - `number`, how many seconds a spawned character keeps a [`ForceField`](./force-field.md). `0` gives no `ForceField`. Defaults to `3`;
- `Neutral` - `boolean`, whether players of any team can spawn here. Defaults to `true`;
- `TeamColor` - [`Color3`](../datatypes/color3.md), the team this spawn belongs to when `Neutral` is `false`. Defaults to grey;
- `AllowTeamChangeOnTouch` - `boolean`, whether a player touching the spawn joins its team, or becomes neutral if the spawn is neutral. Does nothing while `Enabled` is `false`. Defaults to `false`;
- every property of a [`Part`](./part.md).

## Notes

- The character stands on the top face and faces the same way as the `SpawnLocation`, turned only around the Y axis.
