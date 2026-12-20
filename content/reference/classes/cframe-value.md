---
title: CFrameValue
description: Stores a CFrame.
---

## Summary

A `CFrameValue` holds a position and rotation in its `Value` property. Scripts can use it to share state. See [Values](../../guides/values.md).

```luau
local spawnPoint = Instance.new("CFrameValue")
spawnPoint.Value = CFrame.new(0, 10, 0)
print(spawnPoint.Value.Position) --> 0, 10, 0
```

## Properties

- `Value` - [`CFrame`](../datatypes/cframe.md), the stored value. Defaults to the identity `CFrame`;
- `Name`, `ClassName`, `Parent`.

## Notes

- `Changed` passes the new `Value` instead of a property name.
