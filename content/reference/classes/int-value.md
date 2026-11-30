---
title: IntValue
description: Stores a whole number.
---

## Summary

An `IntValue` holds one number in its `Value` property. Scripts can use it to share state, and the leaderboard can show it. See [Values](../../guides/values.md).

```luau
local score = Instance.new("IntValue")
score.Value = 3.7
print(score.Value) --> 4
```

## Properties

- `Value` - `number`, the stored value. Defaults to `0`;
- `Name`, `ClassName`, `Parent`.

## Notes

- Assigned numbers are rounded to the nearest whole number;
- `Changed` passes the new `Value` instead of a property name;
- Value objects in a `leaderstats` folder inside a `Player` are shown on the leaderboard. See [Leaderboards](../../guides/leaderboard.md).
