---
title: DepthOfFieldEffect
description: Blurs things that are closer or farther than the focus distance.
---

## Summary

A `DepthOfFieldEffect` blurs everything that is not at the focus distance. Put it in [`Lighting`](./lighting.md), or in `workspace.CurrentCamera` from a `LocalScript` to affect only that player.

```luau
local focus = Instance.new("DepthOfFieldEffect")
focus.FocusDistance = 30
focus.InFocusRadius = 15
focus.Parent = game:GetService("Lighting")
```

## Properties

- `Enabled` - `boolean`, whether the effect is used. Defaults to `true`;
- `FocusDistance` - `number` from `0`, the distance in studs from the camera to what is in focus. Defaults to `0.05`;
- `InFocusRadius` - `number` from `0`, the distance in studs around `FocusDistance` that stays sharp. Defaults to `10`;
- `FarIntensity` - `number` from `0` to `1`, how much things behind the focus blur. Defaults to `0.75`;
- `NearIntensity` - `number` from `0` to `1`, how much things in front of the focus blur. Defaults to `0.75`;
- `Name`, `ClassName`, `Parent`.

## Notes

- Depth of field only draws at the two highest graphics qualities, and not on the OpenGL backend;
- The blur uses the larger of `FarIntensity` and `NearIntensity` for both sides of the focus, and `InFocusRadius` moves the focus point instead of widening it;
- Only the first enabled `DepthOfFieldEffect` in `Lighting` and the camera is used.
