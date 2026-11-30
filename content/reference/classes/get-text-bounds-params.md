---
title: GetTextBoundsParams
description: Settings for TextService:GetTextBoundsAsync.
---

## Summary

A `GetTextBoundsParams` describes text to measure with [`TextService:GetTextBoundsAsync`](./text-service.md). It cannot be parented to anything.

```luau
local TextService = game:GetService("TextService")

local params = Instance.new("GetTextBoundsParams")
params.Text = "Hello world"
params.Font = Font.fromEnum(Enum.Font.Fredoka)
params.Size = 24
params.Width = 200

local size = TextService:GetTextBoundsAsync(params)
```

## Properties

- `Text` - `string`, the text to measure. Defaults to `""`;
- `Font` - [`Font`](../datatypes/font.md), the font to measure with. Defaults to `Figtree`;
- `Size` - `number`, the text size in pixels. Defaults to `14`;
- `Width` - `number`, the width in pixels the text wraps at. `math.huge` means no wrapping. Defaults to `math.huge`;
- `RichText` - `boolean`, whether `Text` is measured as [rich text](./text-label.md) markup. Defaults to `false`;
- `Name`, `ClassName`.
