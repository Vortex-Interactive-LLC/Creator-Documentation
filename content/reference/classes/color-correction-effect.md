---
title: ColorCorrectionEffect
description: Changes the brightness, contrast, saturation and tint of the whole screen.
---

## Summary

A `ColorCorrectionEffect` changes how the whole screen looks. Put it in [`Lighting`](./lighting.md), or in `workspace.CurrentCamera` from a `LocalScript` to affect only that player.

```luau
local correction = Instance.new("ColorCorrectionEffect")
correction.Saturation = -0.5
correction.TintColor = Color3.fromRGB(255, 220, 190)
correction.Parent = game:GetService("Lighting")
```

## Properties

- `Enabled` - `boolean`, whether the effect is used. Defaults to `true`;
- `Brightness` - `number` from `-1` to `1`, added to every color. Defaults to `0`;
- `Contrast` - `number` from `-1` to `1`, how far colors are pushed from middle gray. Defaults to `0`;
- `Saturation` - `number` from `-1` to `1`, where `-1` is black and white. Defaults to `0`;
- `TintColor` - [`Color3`](../datatypes/color3.md), multiplied with every color. Defaults to white;
- `Name`, `ClassName`, `Parent`.

## Notes

- Several enabled `ColorCorrectionEffect` objects in `Lighting` and the camera combine. `Brightness`, `Contrast`, and `Saturation` add, and `TintColor` values multiply;
- On the OpenGL backend, `TintColor` is approximated with a warm to cool and green to magenta shift.
