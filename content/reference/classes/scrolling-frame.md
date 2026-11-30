---
title: ScrollingFrame
description: A frame whose contents can be scrolled with the mouse wheel or its scroll bar.
---

## Summary

A `ScrollingFrame` is a [`Frame`](./frame.md) with a canvas larger than the frame itself. Children are positioned inside the canvas, and the frame shows a window onto it. It always clips its children to that window, and it draws a scroll bar when the canvas overflows.

```luau
local list = Instance.new("ScrollingFrame")
list.Size = UDim2.new(0, 240, 0, 300)
list.AutomaticCanvasSize = Enum.AutomaticCanvasSize.Y
list.CanvasSize = UDim2.new()
list.Parent = screenGui

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 6)
layout.Parent = list
```

Scale values in a child's `Position` and `Size` are a fraction of the canvas, not of the frame. Scale values in `CanvasSize` are a fraction of the frame's window, which is the frame minus the scroll bar.

## Properties

- `CanvasSize` - [`UDim2`](../datatypes/udim2.md), the size of the canvas. It is never smaller than the window. Defaults to `0, 0, 2, 0`;
- `CanvasPosition` - [`Vector2`](../datatypes/vector2.md), the scroll offset in pixels. Values outside the scrollable range are clamped, so `Vector2.new(0, 1e6)` scrolls to the bottom;
- `AutomaticCanvasSize` - [`Enum.AutomaticCanvasSize`](../globals/enum.md): `None`, `X`, `Y`, or `XY`. On an automatic axis the canvas fits its children, including any `UIPadding`, and `CanvasSize` is ignored. Defaults to `None`;
- `ScrollingDirection` - [`Enum.ScrollingDirection`](../globals/enum.md): `X`, `Y`, or `XY`, the axes the wheel and scroll bar move. A script can still set `CanvasPosition` on any axis. Defaults to `XY`;
- `ScrollingEnabled` - `boolean`, whether the wheel and scroll bar scroll. Defaults to `true`;
- `ScrollBarThickness` - `number`, the width of the scroll bar in pixels. `0` hides it. Defaults to `12`;
- `ScrollBarImageColor3` - [`Color3`](../datatypes/color3.md), the scroll bar color. Defaults to black;
- `ScrollBarImageTransparency` - `number`, the scroll bar transparency. Defaults to `0`;
- `AbsoluteCanvasSize` - [`Vector2`](../datatypes/vector2.md), read-only, the size of the canvas in pixels, including automatic sizing;
- `AbsoluteWindowSize` - [`Vector2`](../datatypes/vector2.md), read-only, the visible area in pixels, which is the frame minus the scroll bar;
- every property of a [`Frame`](./frame.md).

## Notes

- The mouse wheel scrolls the innermost `ScrollingFrame` under the cursor, and the camera does not zoom while the cursor is over one;
- A `ScrollingFrame` does not block clicks on what is behind it unless `Active` is `true`;
- The `Absolute` properties update after layout runs, one frame after a size changes or a child is added.
