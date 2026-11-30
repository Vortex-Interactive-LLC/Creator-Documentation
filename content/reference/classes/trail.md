---
title: Trail
description: A ribbon left behind a moving pair of attachments.
---

## Summary

A `Trail` leaves a fading ribbon behind two [`Attachment`](./attachment.md)s as they move, such as the tip and base of a sword.

```luau
local trail = Instance.new("Trail")
trail.Attachment0 = sword.Tip
trail.Attachment1 = sword.Base
trail.Lifetime = 0.4
trail.Color = ColorSequence.new(Color3.new(1, 1, 1), Color3.new(0.4, 0.7, 1))
trail.LightEmission = 1
trail.Parent = sword
```

## Properties

- `Attachment0`, `Attachment1` - [`Attachment`](./attachment.md) | `nil`, the two edges of the ribbon. Default to `nil`;
- `Enabled` - `boolean`, whether new ribbon is added. Defaults to `true`;
- `Color` - [`ColorSequence`](../datatypes/color-sequence.md), the color from newest to oldest. Defaults to white;
- `Transparency` - [`NumberSequence`](../datatypes/number-sequence.md) with values from `0` to `1`, the transparency from newest to oldest. Defaults to `0` fading to `1`;
- `WidthScale` - [`NumberSequence`](../datatypes/number-sequence.md) with values from `0` to `1000`, multiplied with the width from newest to oldest. Defaults to `1`;
- `Lifetime` - `number` from `0.01` to `600`, how many seconds a piece lasts. Defaults to `2`;
- `MinLength` - `number` from `0` to `1000`, how far in studs the attachments move before a new piece is added. Defaults to `0.1`;
- `MaxLength` - `number` from `0` to `100000`, the longest the trail can be in studs. `0` means no limit. Defaults to `0`;
- `FaceCamera`, `LightEmission`, `Brightness`, `LightInfluence`, `Texture`, `TextureLength`, `TextureMode` - the same as on a [`Beam`](./beam.md);
- `Name`, `ClassName`, `Parent`.

## Methods

- `Clear()` - removes the whole trail at once.

## Notes

- Trails are drawn on each client from the movement that client sees. The ribbon is not saved or replicated.
