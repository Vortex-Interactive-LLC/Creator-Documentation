---
title: SpotLight
description: A light that shines in a cone.
---
<!-- 
SpotLight
Revision 1
Written by KingTasaz on August 28th, 2026
-->

## Summary

A `SpotLight` shines a cone of light from its parent. In a [`Part`](./part.md), the cone points out of the face set by `Face`. In an [`Attachment`](./attachment.md), it starts at the attachment's position and follows its rotation. It is drawn only while it is in the `Workspace`.

```luau
local light = Instance.new("SpotLight")
light.Face = Enum.NormalId.Bottom
light.Angle = 60
light.Range = 30
light.Parent = workspace.CeilingLamp
```

## Properties

- `Brightness` - `number`, how bright the light is. It does not change `Range`. Defaults to `1`;
- `Color` - [`Color3`](../datatypes/color3.md), the color of the light. Defaults to white;
- `Range` - `number` from `0` to `120`, the distance in studs the light reaches. Defaults to `16`;
- `Angle` - `number` from `0` to `180`, the width of the cone in degrees. Defaults to `90`;
- `Face` - [`Enum.NormalId`](../globals/enum.md), the face of the part the light shines out of. Defaults to `Front`;
- `Shadows` - `boolean`, whether the light casts shadows. Defaults to `false`;
- `Enabled` - `boolean`, whether the light shines. Defaults to `true`;
- `Name`, `ClassName`, `Parent`.
