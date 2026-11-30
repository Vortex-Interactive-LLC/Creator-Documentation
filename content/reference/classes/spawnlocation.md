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

A `SpawnLocation` is a [`Part`](./part.md) that player characters spawn on top of. When a character spawns, Vortex picks one enabled `SpawnLocation` in the `Workspace` at random. With none, characters spawn at `0, 0, 0`.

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
- every property of a [`Part`](./part.md).

## Notes

- The character stands on the top face and faces the same way as the `SpawnLocation`, turned only around the Y axis.
