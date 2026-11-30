---
title: UIStroke
description: Draws an outline around the GUI object it is inside.
---

## Summary

Place a `UIStroke` inside a GUI object to outline it. On a text object it outlines the text. The stroke is drawn even when the object's background is fully transparent.

```luau
local stroke = Instance.new("UIStroke")
stroke.Thickness = 2
stroke.Color = Color3.fromRGB(255, 255, 255)
stroke.Parent = frame
```

## Properties

- `Thickness` - `number`, the width of the stroke in pixels. Defaults to `1`;
- `Color` - [`Color3`](../datatypes/color3.md), the color of the stroke. Defaults to black;
- `Transparency` - `number`, the transparency of the stroke. Defaults to `0`;
- `Enabled` - `boolean`, whether the stroke is drawn. Defaults to `true`;
- `LineJoinMode` - [`Enum.LineJoinMode`](../globals/enum.md): `Round`, `Bevel`, or `Miter`, the shape of the stroke at corners. Defaults to `Round`;
- `ApplyStrokeMode` - [`Enum.ApplyStrokeMode`](../globals/enum.md): `Contextual` outlines the text of a text object, and `Border` outlines the object's box. Defaults to `Contextual`;
- `Name`, `ClassName`, `Parent`.
