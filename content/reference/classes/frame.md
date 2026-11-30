---
title: Frame
description: A rectangle used to group and lay out other GUI objects.
---

## Summary

A `Frame` is a box. Use it to group other objects, as a background, or as a panel. It must be inside a [`ScreenGui`](./screen-gui.md), a [`BillboardGui`](./billboard-gui.md), a [`SurfaceGui`](./surface-gui.md), or another GUI object. See [Building GUIs](../../guides/gui.md).

```luau
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0.5, 0, 0, 100)
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame.Parent = screenGui
```

## Properties

- `Position` - [`UDim2`](../datatypes/udim2.md), the position of the object inside its parent. Defaults to `0, 0, 0, 0`;
- `Size` - [`UDim2`](../datatypes/udim2.md), the size of the object. Defaults to `0, 100, 0, 100`;
- `AnchorPoint` - [`Vector2`](../datatypes/vector2.md), the point of the object that `Position` refers to. Defaults to `0, 0`;
- `Rotation` - `number`, the clockwise rotation in degrees. Defaults to `0`. The object turns around its center, and everything inside it turns with it. A child's `Rotation` adds to its parent's. Backgrounds, strokes, images, text and gradients all turn with the object. `AnchorPoint` does not move the pivot, and `AbsolutePosition` and `AbsoluteSize` stay the values from before rotating. See the notes below;
- `Visible` - `boolean`, whether the object and everything inside it are drawn. Defaults to `true`;
- `ZIndex` - `number`, the drawing order among siblings. Higher values are drawn on top. Defaults to `1`;
- `LayoutOrder` - `number`, the order inside a `UIListLayout` or `UIGridLayout` sorted by `LayoutOrder`. Defaults to `0`;
- `BackgroundColor3` - [`Color3`](../datatypes/color3.md), the background color. Defaults to white;
- `BackgroundTransparency` - `number`, the transparency of the background, where `1` is invisible. Defaults to `0`;
- `BorderSizePixel` - `number`, the width in pixels of a border drawn around the object, outside its edges and above its `UICorner` shape. Defaults to `0`. A `UIStroke` on the object replaces it;
- `BorderColor3` - [`Color3`](../datatypes/color3.md), the border color. Defaults to `27, 42, 53` in RGB;
- `ClipsDescendants` - `boolean`, whether children outside the object are cut off. Defaults to `false`;
- `AutomaticSize` - [`Enum.AutomaticSize`](../globals/enum.md): `None`, `X`, `Y`, or `XY`. On the chosen axes the object grows to fit its children, and `Size` becomes the minimum. Children are measured from the object's top-left corner, including the right and bottom `UIPadding` and any `UIListLayout` or `UIGridLayout`. Children sized by `Scale` are measured against that minimum. On a text object it fits the text, wrapping at the object's width when `TextWrapped` is set and that axis is not automatic, and adds any `UIPadding`; it does not fit `TextScaled` text. Does not apply to a [`ScrollingFrame`](./scrolling-frame.md), which has `AutomaticCanvasSize`. Defaults to `None`;
- `Active` - `boolean`, whether the object receives input. Defaults to `false`;
- `AbsolutePosition` - [`Vector2`](../datatypes/vector2.md), read-only, the top-left corner in pixels, relative to the top-left of the game view. `0, 0` while the object is hidden or not yet laid out;
- `AbsoluteSize` - [`Vector2`](../datatypes/vector2.md), read-only, the size in pixels after `Size`, `UIListLayout` and `UIPadding` are applied;
- `AbsoluteRotation` - `number`, read-only, its own `Rotation` plus the `Rotation` of every parent above it, in degrees. `0` while the object is hidden or not yet laid out;
- `Name`, `ClassName`, `Parent`.

## Signals

- `MouseButton1Click()`, `MouseButton2Click()` - fire when a mouse button is pressed and released on the object;
- `MouseButton1Down(x: number, y: number)`, `MouseButton1Up(x: number, y: number)`, `MouseButton2Down(x: number, y: number)`, `MouseButton2Up(x: number, y: number)` - fire when a mouse button is pressed or released on the object, with the pointer position in pixels;
- `MouseEnter(x: number, y: number)`, `MouseLeave(x: number, y: number)` - fire when the pointer moves onto or off the object;
- `Activated(input: InputObject, clickCount: number)` - fires when the object is clicked or tapped;
- `MouseMoved(x: number, y: number)` - fires when the pointer moves over the object;
- `MouseWheelForward(x: number, y: number)`, `MouseWheelBackward(x: number, y: number)` - fire when the mouse wheel turns over the object;
- `InputBegan(input: InputObject)`, `InputChanged(input: InputObject)`, `InputEnded(input: InputObject)` - fire for input over the object. See [`InputObject`](../datatypes/input-object.md).

`MouseMoved`, the wheel signals, and the `Input` signals fire for every visible object under the pointer. The others fire only for buttons and objects with `Active` set to `true`. See [Building GUIs](../../guides/gui.md#responding-to-input).

## Notes

- A rotated object clips its children to the smallest upright rectangle that holds its turned area, so a corner of a tilted `ClipsDescendants` frame can show a little extra;
- Edges of a rotated `Tile` or `Slice` image are not smoothed. Other rotated shapes are;
- Clicks, hovering and scrolling follow the turned shape, so a tilted button responds where it is drawn and not in the box it had before turning;
- A [`TextBox`](./text-box.md) that is rotated, or inside a rotated object, draws its text turned but cannot be clicked into for typing.
