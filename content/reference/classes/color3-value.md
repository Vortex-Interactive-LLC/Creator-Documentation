---
title: Color3Value
description: Stores a Color3.
---

## Summary

A `Color3Value` holds a color in its `Value` property. Scripts can use it to share state. See [Values](../../guides/values.md).

```luau
local teamColor = Instance.new("Color3Value")
teamColor.Value = Color3.fromRGB(255, 128, 0)
print(teamColor.Value == Color3.fromRGB(255, 128, 0)) --> true
```

## Properties

- `Value` - [`Color3`](../datatypes/color3.md), the stored value. Defaults to black, `0, 0, 0`;
- `Name`, `ClassName`, `Parent`.

## Notes

- `Changed` passes the new `Value` instead of a property name.
