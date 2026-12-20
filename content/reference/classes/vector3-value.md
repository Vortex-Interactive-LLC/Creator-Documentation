---
title: Vector3Value
description: Stores a Vector3.
---

## Summary

A `Vector3Value` holds a position or direction in its `Value` property. Scripts can use it to share state. See [Values](../../guides/values.md).

```luau
local spawnPoint = Instance.new("Vector3Value")
spawnPoint.Value = Vector3.new(0, 10, 0)
print(spawnPoint.Value) --> 0, 10, 0
```

## Properties

- `Value` - [`Vector3`](../datatypes/vector3.md), the stored value. Defaults to `0, 0, 0`;
- `Name`, `ClassName`, `Parent`.

## Notes

- `Changed` passes the new `Value` instead of a property name.
