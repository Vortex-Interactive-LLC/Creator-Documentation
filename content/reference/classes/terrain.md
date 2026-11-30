---
title: Terrain
description: The voxel terrain of a game and the look of its water.
---

## Summary

`Terrain` holds the voxel terrain of the game and the settings that control how its water looks. It is `workspace.Terrain`. See the [Water guide](../../guides/water.md).

`Terrain` cannot be created or destroyed. Terrain is made of cells that are 4 studs wide. Each cell has an [`Enum.TerrainMaterial`](../globals/enum.md) and an occupancy from `0` (empty) to `1` (full). Solid cells are drawn as a smooth surface that players can walk on. Water cells fill with water, and players can swim in them.

Methods that change terrain from a server `Script` are sent to every player. Called from a `LocalScript`, they change terrain only for that player until the server next changes the same area.

```luau
local terrain = workspace.Terrain
terrain:FillBall(Vector3.new(0, 10, 0), 20, Enum.TerrainMaterial.Rock)
terrain:FillBlock(CFrame.new(60, 0, 0), Vector3.new(40, 8, 40), Enum.TerrainMaterial.Water)
```

## Properties

- `WaterColor` - [`Color3`](../datatypes/color3.md), the color of the water. Defaults to `12, 84, 92` in RGB;
- `WaterReflectance` - `number` from `0` to `1`, how strongly the water reflects the sky and the sun. Defaults to `1`;
- `WaterTransparency` - `number` from `0` to `1`, where `0` is opaque and `1` is clear. Defaults to `0.3`;
- `WaterWaveSize` - `number` from `0` to `2`, how tall the waves are. `0` is a flat surface. Defaults to `0.4`;
- `WaterWaveSpeed` - `number` from `0` to `10`, how fast the waves move. Defaults to `1`;
- `MaterialColors` - `string`, the colors set with `SetMaterialColor`, in an internal format;
- `Name`, `ClassName`, `Parent`.

## Methods

- `FillBlock(cframe: CFrame, size: Vector3, material: Enum.TerrainMaterial)` - fills a box;
- `FillBall(center: Vector3, radius: number, material: Enum.TerrainMaterial)` - fills a sphere;
- `FillCylinder(cframe: CFrame, height: number, radius: number, material: Enum.TerrainMaterial)` - fills a cylinder along the `Y` axis of `cframe`;
- `FillWedge(cframe: CFrame, size: Vector3, material: Enum.TerrainMaterial)` - fills a wedge;
- `FillRegion(region: Region3, resolution: number, material: Enum.TerrainMaterial)` - fills a [`Region3`](../datatypes/region3.md). `resolution` must be `4`;
- `Clear()` - removes all terrain;
- `ReadVoxels(region: Region3, resolution: number)` - returns two 3D arrays indexed `[x][y][z]`: the materials and the occupancies from `0` to `1`;
- `WriteVoxels(region: Region3, resolution: number, materials: {any}, occupancy: {any})` - writes arrays of the same shape that `ReadVoxels` returns. They must match the size of the region;
- `ReplaceMaterial(region: Region3, resolution: number, from: Enum.TerrainMaterial, to: Enum.TerrainMaterial)` - changes every `from` cell in the region into `to`. With `from` set to `Air`, empty cells are filled with `to`;
- `CopyRegion(region: Region3): TerrainRegion` - returns a [`TerrainRegion`](../datatypes/terrain-region.md) with a copy of the cells;
- `PasteRegion(terrainRegion: TerrainRegion, corner: Vector3int16, pasteEmptyCells: boolean)` - writes a `TerrainRegion` back with its lowest corner at the cell `corner`, a [`Vector3int16`](../datatypes/vector3int16.md). Empty cells are skipped unless `pasteEmptyCells` is `true`.;
- `SetMaterialColor(material: Enum.TerrainMaterial, color: Color3)` - changes the color of a material;
- `GetMaterialColor(material: Enum.TerrainMaterial): Color3` - returns the color of a material;
- `WorldToCell(position: Vector3): Vector3` - returns the cell that holds a world position;
- `CellCenterToWorld(x: number, y: number, z: number): Vector3` - returns the world position of the middle of a cell.

## Notes

- Filling with `Enum.TerrainMaterial.Air` carves terrain away. Filling with `Enum.TerrainMaterial.Water` fills only empty cells and never removes solid terrain;
- For the methods that take `resolution`, it must be `4`, and the region is widened to whole cells;
- A region of more than about four million cells raises an error. The terrain can hold up to 16,384 chunks, each 64 studs wide, before writes raise an error;
- The water properties apply to all terrain water.
