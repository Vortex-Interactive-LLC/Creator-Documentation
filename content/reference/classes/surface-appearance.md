---
title: SurfaceAppearance
description: Replaces the color texture of a MeshPart.
---

## Summary

A `SurfaceAppearance` placed inside a [`MeshPart`](./mesh-part.md) sets the image drawn on its mesh. It takes the place of the mesh part's `TextureID`.

```luau
local appearance = Instance.new("SurfaceAppearance")
appearance.ColorMap = 123456
appearance.Parent = workspace.Statue
```

## Properties

- `ColorMap` - `number`, the asset id of an [uploaded image](../../guides/meshes-and-textures.md) drawn on the mesh. When `0`, the mesh part's `TextureID` is used. Defaults to `0`;
- `NormalMap` - `number`, the image asset id of a tangent-space normal map. Defaults to `0`;
- `MetalnessMap` - `number`, the image asset id of a grayscale map where white is metal. Defaults to `0`;
- `RoughnessMap` - `number`, the image asset id of a grayscale map where white is rough and black is shiny. Defaults to `0`;
- `Color` - [`Color3`](../datatypes/color3.md), multiplied with the `ColorMap`. Defaults to white;
- `AlphaMode` - [`Enum.AlphaMode`](../globals/enum.md). `Overlay` shows the part's `Color` through see-through areas of the `ColorMap`, and `Transparency` cuts those areas out. Defaults to `Overlay`;
- `Name`, `ClassName`, `Parent`.

## Notes

- Only a `MeshPart` uses it. Inside any other part it does nothing;
- Only the first `SurfaceAppearance` of a mesh part is used;
- A `Decal` or `Texture` on the same mesh part turns the normal, metalness and roughness maps off.
