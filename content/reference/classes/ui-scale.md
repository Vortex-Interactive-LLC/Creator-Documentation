---
title: UIScale
description: Scales the GUI object it is inside and everything in that object.
---

## Summary

Place a `UIScale` inside a GUI object to multiply the size of that object and of everything inside it. Pixel offsets, text size, `UIStroke` thickness, `UIPadding`, `UIListLayout` padding, and the `UICorner` offset all grow with it.

```luau
local scale = Instance.new("UIScale")
scale.Scale = 1.5
scale.Parent = panel
```

The object keeps its `Position` and `AnchorPoint`, so it grows from its anchor point. Scales inside scales multiply. `AbsoluteSize` reports the scaled size.

## Properties

- `Scale` - `number` from `0` to `100`, multiplied with the size of the object and its contents. Defaults to `1`;
- `Name`, `ClassName`, `Parent`.
