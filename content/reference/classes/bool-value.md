---
title: BoolValue
description: Stores a boolean.
---

## Summary

A `BoolValue` holds one boolean in its `Value` property. Scripts can use it to share state, and the leaderboard can show it. See [Values](../../guides/values.md).

```luau
local flag = Instance.new("BoolValue")
flag.Value = true
print(flag.Value) --> true
```

## Properties

- `Value` - `boolean`, the stored value. Defaults to `false`;
- `Name`, `ClassName`, `Parent`.

## Notes

- `Changed` passes the new `Value` instead of a property name;
- Value objects in a `leaderstats` folder inside a `Player` are shown on the leaderboard. See [Leaderboards](../../guides/leaderboard.md).
