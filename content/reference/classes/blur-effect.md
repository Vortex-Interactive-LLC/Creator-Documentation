---
title: BlurEffect
description: Blurs the whole screen.
---

## Summary

A `BlurEffect` blurs everything on the screen. Put it in [`Lighting`](./lighting.md), or in `workspace.CurrentCamera` from a `LocalScript` to affect only that player.

```luau
local blur = Instance.new("BlurEffect")
blur.Size = 16
blur.Parent = game:GetService("Lighting")
```

## Properties

- `Enabled` - `boolean`, whether the effect is used. Defaults to `true`;
- `Size` - `number` from `0` to `56`, how far the blur spreads in pixels. Defaults to `24`;
- `Name`, `ClassName`, `Parent`.

## Notes

- Blur does not draw on the OpenGL backend;
- Only the first enabled `BlurEffect` in `Lighting` and the camera is used.
