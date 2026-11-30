---
title: Model
description: A container that groups parts and moves them together.
---
<!-- 
Model
Revision 1
Written by KingTasaz on August 28th, 2026
-->

## Summary

A `Model` groups instances. Moving a model with `PivotTo`, `MoveTo`, or `TranslateBy` moves every part inside it. Grouping parts in a model does not join them physically; use a [`WeldConstraint`](./weld-constraint.md) for that. A player's [character](./character.md) is a model.

```luau
local model = workspace.House
model:PivotTo(CFrame.new(0, 10, 0) * CFrame.Angles(0, math.rad(90), 0))
print(model:GetExtentsSize())
```

## Properties

- `PrimaryPart` - [`Part`](./part.md) | `nil`, the part whose pivot is the model's pivot. Defaults to `nil`;
- `WorldPivot` - [`CFrame`](../datatypes/cframe.md), the pivot used when `PrimaryPart` is `nil`. Until it is set or the model is moved, it is the center of the model's parts with no rotation. Setting it moves the pivot without moving any part;
- `Locked` - `boolean`, whether the model's parts can be selected by clicking them in Vortex Studio. Defaults to `false`;
- `Name`, `ClassName`, `Parent`.

## Methods

- `GetPivot(): CFrame` - returns the pivot of `PrimaryPart`, or `WorldPivot` when `PrimaryPart` is `nil`;
- `PivotTo(target: CFrame)` - moves and rotates every part in the model so the pivot is at `target`;
- `MoveTo(position: Vector3)` - moves every part so the position of `PrimaryPart`, or the center of the parts when `PrimaryPart` is `nil`, is at `position`. Rotation is unchanged;
- `TranslateBy(offset: Vector3)` - moves every part by `offset`. Rotation is unchanged;
- `GetBoundingBox(): (CFrame, Vector3)` - returns the center and size of the smallest box around the model's parts, rotated to match the pivot. A model with no parts returns its pivot and `0, 0, 0`;
- `GetExtentsSize(): Vector3` - returns the size from `GetBoundingBox`;
- every method of an [`Instance`](./instance.md).

## Notes

- The methods above include parts at any depth inside the model, including parts in nested models.
