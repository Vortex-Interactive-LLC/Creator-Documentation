---
title: Highlight
description: Draws a colored fill and outline over a part or model.
---

## Summary

A `Highlight` tints and outlines the part or model it is attached to. By default that is its parent. Set `Adornee` to highlight something else.

```luau
local highlight = Instance.new("Highlight")
highlight.FillColor = Color3.fromRGB(255, 200, 0)
highlight.FillTransparency = 0.6
highlight.OutlineColor = Color3.new(1, 1, 1)
highlight.Parent = workspace.Statue
```

## Properties

- `Adornee` - [`Instance`](./instance.md) | `nil`, the part or model to highlight. When `nil`, the parent is used. Defaults to `nil`;
- `Enabled` - `boolean`, whether the highlight is drawn. Defaults to `true`;
- `FillColor` - [`Color3`](../datatypes/color3.md), the color drawn over the parts. Defaults to red;
- `FillTransparency` - `number` from `0` to `1`, the transparency of the fill. Defaults to `0.5`;
- `OutlineColor` - [`Color3`](../datatypes/color3.md), the color of the outline. Defaults to white;
- `OutlineTransparency` - `number` from `0` to `1`, the transparency of the outline. Defaults to `0`;
- `DepthMode` - [`Enum.HighlightDepthMode`](../globals/enum.md). `AlwaysOnTop` shows the highlight through other parts, and `Occluded` hides it behind them. Defaults to `AlwaysOnTop`;
- `Name`, `ClassName`, `Parent`.

## Notes

- A model highlights up to 128 of its parts;
- Wedges, corner wedges, and mesh parts are highlighted as their bounding box;
- Parts added to or removed from a highlighted model are picked up within a quarter of a second;
- The outline follows the outer edge of the whole model, not each part.
