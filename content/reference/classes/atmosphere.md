---
title: Atmosphere
description: Adds distance haze that replaces the fog settings of Lighting.
---

## Summary

An `Atmosphere` placed in [`Lighting`](./lighting.md) fades distant parts into a haze. While one exists, it replaces `Lighting.FogStart`, `FogEnd` and `FogColor`.

```luau
local atmosphere = Instance.new("Atmosphere")
atmosphere.Density = 0.3
atmosphere.Color = Color3.fromRGB(190, 200, 220)
atmosphere.Parent = game:GetService("Lighting")
```

## Properties

- `Density` - `number` from `0` to `1`. Higher values bring the haze closer. Defaults to `0.395`;
- `Color` - [`Color3`](../datatypes/color3.md), the haze color. It is mixed with the sky color and darkens at night. Defaults to `199, 170, 107` in RGB;
- `Haze` - `number` from `0` to `10`, extra haze on top of `Density`. Defaults to `0`;
- `Decay` - [`Color3`](../datatypes/color3.md), the color of the sky away from the horizon. Defaults to `92, 60, 13` in RGB;
- `Glare` - `number` from `0` to `10`, a brighter glow around the sun. Defaults to `0`;
- `Offset` - `number` from `0` to `1`, how far from the camera the haze begins. Defaults to `0`;
- `Name`, `ClassName`, `Parent`.

## Notes

- Only the first `Atmosphere` in `Lighting` is used;
- The haze is drawn as distance fog and a sky tint. It does not scatter light.
