---
title: PointLight
description: A light that shines in every direction from one point.
---
<!-- 
PointLight
Revision 1
Written by KingTasaz on August 28th, 2026
-->

## Summary

A `PointLight` lights everything within `Range` of its parent. In a [`Part`](./part.md), it shines from the part's center. In an [`Attachment`](./attachment.md), it shines from the attachment's position. It is drawn only while it is in the `Workspace`.

```luau
local light = Instance.new("PointLight")
light.Color = Color3.fromRGB(255, 200, 120)
light.Range = 20
light.Parent = workspace.Lamp
```

## Properties

- `Brightness` - `number`, how bright the light is. It does not change `Range`. Defaults to `2`;
- `Color` - [`Color3`](../datatypes/color3.md), the color of the light. Defaults to white;
- `Range` - `number` from `0` to `120`, the distance in studs the light reaches. Defaults to `30`;
- `Shadows` - `boolean`, whether the light casts shadows. Defaults to `false`;
- `Enabled` - `boolean`, whether the light shines. Defaults to `true`;
- `Name`, `ClassName`, `Parent`.
