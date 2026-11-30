---
title: NumberValue
description: Stores a number.
---

## Summary

A `NumberValue` holds one number in its `Value` property. Scripts can use it to share state, and the leaderboard can show it. See [Values](../../guides/values.md).

```luau
local speed = Instance.new("NumberValue")
speed.Value = 3.7
print(speed.Value) --> 3.7
```

## Properties

- `Value` - `number`, the stored value. Defaults to `0`;
- `Name`, `ClassName`, `Parent`.

## Notes

- `Changed` passes the new `Value` instead of a property name;
- Value objects in a `leaderstats` folder inside a `Player` are shown on the leaderboard. See [Leaderboards](../../guides/leaderboard.md).
