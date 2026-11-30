---
title: StringValue
description: Stores a string.
---

## Summary

A `StringValue` holds one string in its `Value` property. Scripts can use it to share state, and the leaderboard can show it. See [Values](../../guides/values.md).

```luau
local message = Instance.new("StringValue")
message.Value = "Hello"
print(message.Value) --> Hello
```

## Properties

- `Value` - `string`, the stored value. Defaults to `""`;
- `Name`, `ClassName`, `Parent`.

## Notes

- `Changed` passes the new `Value` instead of a property name;
- Value objects in a `leaderstats` folder inside a `Player` are shown on the leaderboard. See [Leaderboards](../../guides/leaderboard.md).
