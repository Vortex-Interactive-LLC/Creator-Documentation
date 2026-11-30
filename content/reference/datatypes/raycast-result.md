---
title: RaycastResult
description: The hit returned by a raycast.
---
<!-- 
RaycastResult
Revision 1
Written by Kindtracker on September 19, 2026
-->

## Summary

A `RaycastResult` describes what a cast hit. [`Workspace:Raycast`](../classes/workspace.md), `Spherecast`, and `Blockcast` return one, or `nil` when nothing is hit.

```luau
local result = workspace:Raycast(Vector3.new(0, 50, 0), Vector3.new(0, -100, 0))
if result then
	print(result.Instance.Name, result.Position, result.Distance)
end
```

## Properties

- `Instance` - [`Part`](../classes/part.md) | [`Terrain`](../classes/terrain.md), the part or terrain that was hit;
- `Position` - [`Vector3`](./vector3.md), the point of the hit;
- `Normal` - [`Vector3`](./vector3.md), the direction the hit surface faces;
- `Distance` - `number`, the distance from the origin to the hit;
- `Material` - `Enum.Material`, the material at the hit.
