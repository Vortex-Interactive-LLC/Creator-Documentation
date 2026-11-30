---
title: SurfaceGui
description: A GUI drawn on a face of a part.
---

## Summary

A `SurfaceGui` draws its GUI children on one face of a [`Part`](./part.md). See [Building GUIs](../../guides/gui.md).

```luau
local surface = Instance.new("SurfaceGui")
surface.Face = Enum.NormalId.Front
surface.Parent = workspace.Screen

local label = Instance.new("TextLabel")
label.Size = UDim2.fromScale(1, 1)
label.Text = "Welcome"
label.Parent = surface
```

## Properties

- `Face` - [`Enum.NormalId`](../globals/enum.md): `Right`, `Top`, `Back`, `Left`, `Bottom`, or `Front`. Defaults to `Front`;
- `Adornee` - [`Instance`](./instance.md) | `nil`, the part the GUI is drawn on. When `nil`, the part the `SurfaceGui` is inside is used. Defaults to `nil`;
- `SizingMode` - [`Enum.SurfaceGuiSizingMode`](../globals/enum.md): `FixedSize` gives the GUI a canvas of `CanvasSize` pixels, and `PixelsPerStud` makes the canvas as big as the face is at `PixelsPerStud`. Defaults to `FixedSize`;
- `CanvasSize` - [`Vector2`](../datatypes/vector2.md) from `1` to `4096` on each axis, the size of the canvas in pixels when `SizingMode` is `FixedSize`. Defaults to `800, 600`;
- `PixelsPerStud` - `number` from `1` to `4096`, the resolution of the surface when `SizingMode` is `PixelsPerStud`. Defaults to `50`;
- `LightInfluence` - `number` from `0` to `1`, how much the lighting of the world affects the colors of the GUI. Defaults to `0`;
- `Brightness` - `number` from `0` to `1000`, multiplied with the colors of the GUI. Defaults to `1`;
- `ZOffset` - `number`, the order in which overlapping surfaces are drawn. Higher values are drawn on top. Defaults to `0`;
- `ClipsDescendants` - `boolean`, whether anything outside the canvas is cut off. Defaults to `false`;
- `ToolPunchThroughDistance` - `number` from `0`, the distance in studs within which a click on an active object in the GUI does not also activate the held tool. Defaults to `0`;
- `ZIndexBehavior` - [`Enum.ZIndexBehavior`](../globals/enum.md). `Global` compares the `ZIndex` of every object in the GUI, and `Sibling` compares objects with the same parent. Defaults to `Global`;
- `ResetOnSpawn` - `boolean`, whether a copy in `PlayerGui` is replaced when the player respawns. Defaults to `true`;
- `MaxDistance` - `number` from `0`, the furthest distance in studs the GUI is shown from. `0` uses a limit of 600 studs. Defaults to `0`;
- `AlwaysOnTop` - `boolean`, whether the GUI is drawn over 3D objects in front of it. Defaults to `false`;
- `Active` - `boolean`, whether the GUI objects inside receive clicks. Defaults to `true`;
- `Enabled` - `boolean`, whether the GUI is drawn. Defaults to `true`;
- `Name`, `ClassName`, `Parent`.

## Notes

- GUI objects inside a `SurfaceGui` fire the same input signals as on screen. See [`Frame`](./frame.md).
