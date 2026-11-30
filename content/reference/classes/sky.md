---
title: Sky
description: Replaces the sky with a skybox and sets the stars and celestial bodies.
---

## Summary

A `Sky` placed in [`Lighting`](./lighting.md) changes how the sky looks. With six face images it draws a skybox. With no images, the built-in day and night sky is drawn.

```luau
local sky = Instance.new("Sky")
sky.StarCount = 1500
sky.SunAngularSize = 30
sky.Parent = game:GetService("Lighting")
```

## Properties

- `SkyboxBk`, `SkyboxDn`, `SkyboxFt`, `SkyboxLf`, `SkyboxRt`, `SkyboxUp` - `number`, the image asset ids of the back, down, front, left, right, and up faces. A face left at `0` shows the built-in sky. Default to `0`;
- `StarCount` - `number` from `0` to `5000`, how many stars are drawn at night. Defaults to `3000`;
- `CelestialBodiesShown` - `boolean`, whether the sun and moon are drawn. Defaults to `true`;
- `SunAngularSize` - `number` from `0` to `60`, the size of the sun in degrees. Defaults to `21`;
- `MoonAngularSize` - `number` from `0` to `60`, the size of the moon in degrees. Defaults to `11`;
- `SunTextureId`, `MoonTextureId` - `number`, the image asset ids drawn in place of the built-in sun and moon. `0` draws the built-in ones. Default to `0`;
- `SkyboxOrientation` - [`Vector3`](../datatypes/vector3.md), the rotation of the skybox in degrees. Defaults to `0, 0, 0`;
- `Name`, `ClassName`, `Parent`.

## Notes

- Only the first `Sky` in `Lighting` is used;
- The sun, moon and stars are drawn over the skybox.
