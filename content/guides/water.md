---
title: Water
description: Add terrain water that characters swim in and parts float on.
---

## Summary

Water is terrain filled with `Enum.TerrainMaterial.Water`. Characters swim in it, unanchored parts float on it, and the camera shows an underwater view below its surface. See [`Terrain`](../reference/classes/terrain.md).

```luau
local terrain = workspace.Terrain
terrain:FillBlock(CFrame.new(0, -8, 0), Vector3.new(128, 16, 128), Enum.TerrainMaterial.Water)
```

## Adding water

Water is added from a script with the `Terrain` fill methods and `Enum.TerrainMaterial.Water`. The terrain editor in Vortex Studio does not offer the `Water` material.

- Water fills only empty cells and never replaces solid terrain;
- Filling with `Enum.TerrainMaterial.Air` removes water.

## How it looks

The `Terrain` properties `WaterColor`, `WaterReflectance`, `WaterTransparency`, `WaterWaveSize`, and `WaterWaveSpeed` set the look of all water in the game. Waves move only the top surface.

## Swimming

A character swims when it is deep enough in water. `humanoid:GetState()` returns `Enum.HumanoidStateType.Swimming` while it does.

```luau
local humanoid = game:GetService("Players").LocalPlayer.Character:WaitForChild("Humanoid")
humanoid.StateChanged:Connect(function(_, new)
	if new == Enum.HumanoidStateType.Swimming then
		print("swimming")
	end
end)
```

- Movement follows the camera direction, so looking down and moving swims downward;
- The jump key swims upward;
- At the surface, the character floats and cannot swim above it.

## Floating parts

Unanchored parts that are partly under the surface are pushed up and slowed down. Anchored parts do not move.

## Notes

- The underwater view turns on while the camera is below the surface;
- Raycasts and shape casts hit water unless `RaycastParams.IgnoreWater` is `true`;
- Older places with `WaterRegion` boxes load them as terrain water. See [`WaterRegion`](../reference/classes/water-region.md).
