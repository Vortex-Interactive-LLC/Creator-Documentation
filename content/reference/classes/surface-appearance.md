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

- `ColorMap` - `number`, the asset id of an [uploaded image](../../guides/meshes-and-textures.md) drawn on the mesh. When `0`, the mesh part's `TextureID` is used;
- `NormalMap` - `number`, an image asset id of a tangent-space normal map that adds surface detail;
- `MetalnessMap` - `number`, a grayscale image asset id. White is metal;
- `RoughnessMap` - `number`, a grayscale image asset id. White is rough, black is shiny;
- `Color` - [`Color3`](../datatypes/color3.md), tints the `ColorMap`. Defaults to white;
- `AlphaMode` - `Enum.AlphaMode`. `Overlay` shows the part's `Color` through see-through areas of the `ColorMap` and is the default. `Transparency` cuts those areas out;
- `Name`, `ClassName`, `Parent`.

## Notes

- Only a `MeshPart` uses it. Inside any other part it does nothing;
- Only the first `SurfaceAppearance` of a mesh part is used;
- A `Decal` or `Texture` on the same mesh part turns the normal, metalness and roughness maps off.
