---
title: ImageLabel
description: A GUI object that displays an image.
---

## Summary

An `ImageLabel` is a GUI box that draws an image. See [Building GUIs](../../guides/gui.md).

```luau
local icon = Instance.new("ImageLabel")
icon.Size = UDim2.fromOffset(64, 64)
icon.Image = 1234567
icon.BackgroundTransparency = 1
icon.Parent = screenGui
```

## Properties

- `Image` - `number`, the asset id of an [uploaded image](../../guides/meshes-and-textures.md). `0` draws no image. Defaults to `0`;
- `ImageColor3` - [`Color3`](../datatypes/color3.md), multiplied with the image. Defaults to white;
- `ImageTransparency` - `number`, the transparency of the image, where `1` is invisible. Defaults to `0`;
- `ScaleType` - [`Enum.ScaleType`](../globals/enum.md): `Stretch` fills the box, `Fit` keeps the aspect ratio and centers the image, `Crop` fills the box and trims the image, `Tile` repeats the image across the box, `Slice` stretches the middle and edges of the image while keeping its corners at their original size. Defaults to `Stretch`;
- `ResampleMode` - [`Enum.ResamplerMode`](../globals/enum.md): `Default` smooths the image when it is scaled, and `Pixelated` keeps hard pixel edges. Defaults to `Default`;
- `ImageRectOffset` - [`Vector2`](../datatypes/vector2.md), the top-left corner in pixels of the part of the image to draw. Defaults to `0, 0`;
- `ImageRectSize` - [`Vector2`](../datatypes/vector2.md), the size in pixels of that part. `0, 0` draws the whole image. Defaults to `0, 0`. The part is clamped to the image, and `ScaleType` applies to it instead of the whole image;
- `TileSize` - [`UDim2`](../datatypes/udim2.md), the size of one repeat when `ScaleType` is `Tile`. The scale part is a fraction of the box. Defaults to `1, 0, 1, 0`, one repeat the size of the box. Tiles that would number more than 4096, or are smaller than a pixel, are drawn as `Stretch`. `Tile` ignores `UICorner`;
- `SliceCenter` - [`Rect`](../datatypes/rect.md), the stretchable middle of the image in pixels, used when `ScaleType` is `Slice`. Everything outside it is a corner or an edge. A `Rect` with no area draws as `Stretch`. Defaults to a `Rect` with no area. It is measured within `ImageRectOffset` and `ImageRectSize` when those are set;
- `SliceScale` - `number`, multiplied with the size of the corners and edges. Corners shrink together when the box is too small to fit them. `Slice` ignores `UICorner`. Defaults to `1`;
- every property of a [`Frame`](./frame.md).

## Signals

- every signal of a [`Frame`](./frame.md).
