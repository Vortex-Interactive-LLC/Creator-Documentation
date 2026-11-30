---
title: MeshPart
description: A part that has the shape of an uploaded model.
---

## Summary

A `MeshPart` is a [`Part`](./part.md) whose shape comes from an uploaded model, set with `MeshId`. It has every property, method, and signal of a `Part`.

```luau
local mesh = Instance.new("MeshPart")
mesh.MeshId = 1234567
mesh.TextureID = 7654321
mesh.Parent = workspace
``` See [Meshes & Textures](../../guides/meshes-and-textures.md).

## Properties

- `MeshId` - `number`, the asset id of the model. `0` draws the part as a block. Defaults to `0`;
- `TextureID` - `number`, the asset id of the image wrapped on the model. `0` uses the part's `Color`. Defaults to `0`;
- `CollisionFidelity` - [`Enum.CollisionFidelity`](../globals/enum.md), how closely collisions follow the shape of the model: `Box`, `Hull`, `PreciseConvexDecomposition`, `Default`, or `Tunable`. Defaults to `Default`;
- every property of a [`Part`](./part.md).
