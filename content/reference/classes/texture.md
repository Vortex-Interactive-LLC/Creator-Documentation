---
title: Texture
description: Tiles an image over one face of a part.
---

## Summary

A `Texture` repeats an image over one face of the part it is a child of. It works like a [`Decal`](./decal.md), but the image is tiled instead of stretched. For your own images, see [Meshes & Textures](../../guides/meshes-and-textures.md).

```luau
local texture = Instance.new("Texture")
texture.Texture = 1234567
texture.Face = Enum.NormalId.Top
texture.StudsPerTileU = 4
texture.StudsPerTileV = 4
texture.Parent = workspace.Floor
```

## Properties

- `Texture` - `number`, the asset id of an [uploaded image](../../guides/meshes-and-textures.md). `0` draws nothing. Defaults to `0`;
- `Face` - [`Enum.NormalId`](../globals/enum.md), the face of the part the image is on. Defaults to `Front`;
- `StudsPerTileU`, `StudsPerTileV` - `number` from `0.01`, how many studs one copy of the image covers across and up the face. Default to `2`;
- `OffsetStudsU`, `OffsetStudsV` - `number`, how far in studs the tiling is shifted across and up the face. Default to `0`;
- `Color3` - [`Color3`](../datatypes/color3.md), multiplied with the image. Defaults to white;
- `Transparency` - `number` from `0` to `1`, where `1` is invisible. Defaults to `0`;
- `ZIndex` - `number`, the drawing order when several images are on the same face. Higher values are drawn on top. Defaults to `1`;
- `Name`, `ClassName`, `Parent`.

## Notes

- The notes on [`Decal`](./decal.md) also apply to a `Texture`.
