---
title: BillboardGui
description: A GUI container drawn at a point in the world, facing the camera.
---

## Summary

A `BillboardGui` draws its GUI children at a part or model in the world. It always faces the camera and keeps the same size on screen. See the [Building GUIs guide](../../guides/gui.md).

```luau
local billboard = Instance.new("BillboardGui")
billboard.Size = UDim2.fromOffset(200, 50)
billboard.StudsOffset = Vector3.new(0, 3, 0)
billboard.Parent = workspace.Sign

local label = Instance.new("TextLabel")
label.Size = UDim2.fromScale(1, 1)
label.Text = "Shop"
label.Parent = billboard
```

## Properties

- `Adornee` - [`Instance`](./instance.md) | `nil`, the part or model the GUI is drawn at. When `nil`, the part or model the `BillboardGui` is inside is used. Defaults to `nil`;
- `Size` - [`UDim2`](../datatypes/udim2.md), the size of the GUI. Defaults to `0, 200, 0, 50`;
- `StudsOffset` - [`Vector3`](../datatypes/vector3.md), an offset in studs relative to the camera's view. Defaults to `0, 0, 0`;
- `StudsOffsetWorldSpace` - [`Vector3`](../datatypes/vector3.md), an offset in studs in world space. Defaults to `0, 0, 0`;
- `MaxDistance` - `number` from `0`, the furthest distance in studs the GUI is shown from. `0` means no limit. Defaults to `0`;
- `AlwaysOnTop` - `boolean`, whether the GUI is drawn over 3D objects in front of it. Defaults to `false`;
- `ClipsDescendants` - `boolean`, whether children outside `Size` are cut off. Defaults to `true`;
- `Active` - `boolean`, whether the GUI objects inside receive clicks. This works only while the `BillboardGui` is in the player's `PlayerGui`. Defaults to `false`;
- `ResetOnSpawn` - `boolean`, whether a copy in `PlayerGui` is replaced when the player respawns. Defaults to `true`;
- `Enabled` - `boolean`, whether the GUI is drawn. Defaults to `true`;
- `AbsolutePosition`, `AbsoluteSize` - [`Vector2`](../datatypes/vector2.md), read-only, the position and size on screen in pixels;
- `AbsoluteRotation` - `number`, read-only, the rotation on screen in degrees;
- `Name`, `ClassName`, `Parent`.
