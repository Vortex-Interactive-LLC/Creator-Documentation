---
title: Lighting
description: The service that controls the time of day, ambient light, and fog.
---
<!-- 
Lighting
Revision 1
Written by KingTasaz on August 28th, 2026
-->

## Summary

`Lighting` sets the sun position, ambient light, and fog for the whole game. A [`Sky`](./sky.md), an [`Atmosphere`](./atmosphere.md), and post effects such as [`BloomEffect`](./bloom-effect.md) take effect when they are children of `Lighting`. See [Lighting effects](../../guides/lighting-effects.md).

```luau
local Lighting = game:GetService("Lighting")
Lighting.ClockTime = 18
Lighting.FogEnd = 500
```

## Properties

- `ClockTime` - `number` from `0` to `24`, the time of day in hours. Values outside the range wrap, so `25` becomes `1`. Defaults to `14`;
- `GeographicLatitude` - `number`, the latitude in degrees used to place the sun and moon. Defaults to `41.733`;
- `Brightness` - `number` from `0`, the strength of the sunlight. Defaults to `2`;
- `Ambient` - [`Color3`](../datatypes/color3.md), the light every surface receives regardless of direction. Defaults to `0.93, 0.95, 1`;
- `FogColor` - [`Color3`](../datatypes/color3.md), the color of the fog. Until it is set, it follows the color of the sky at the horizon;
- `FogStart` - `number` from `0`, the distance in studs from the camera where fog begins. Defaults to `0`;
- `FogEnd` - `number` from `0`, the distance in studs where fog is at full strength. Defaults to `100000`;
- `Name`, `ClassName`, `Parent`.

## Notes

- While an [`Atmosphere`](./atmosphere.md) is in `Lighting`, its properties set the fog and `FogColor`, `FogStart`, and `FogEnd` are ignored;
- Changes the server makes replicate to every client.
