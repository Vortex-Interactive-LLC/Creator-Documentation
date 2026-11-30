---
title: WaterRegion
description: A removed class that older places used for water.
---

## Summary

`WaterRegion` is no longer a class. When a place that contains a `WaterRegion` loads, each one is replaced by terrain water that fills the same box. Use [`Terrain:FillBlock`](./terrain.md) with `Enum.TerrainMaterial.Water` to add water. See the [Water guide](../../guides/water.md).

## Notes

- A `WaterRegion` too large for the terrain is skipped, and the rest of the place still loads.
