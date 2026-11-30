---
title: Values
description: Store simple script-visible values in Vortex.
---
## Summary

Values are simple containers used to store small pieces of state like counters or labels. Vortex provides `IntValue`, `NumberValue`, `StringValue`, `BoolValue`, and `ObjectValue`.

## Available containers

| Class | Stores | Default |
| --- | --- | --- |
| [`IntValue`](../reference/classes/int-value.md) | A whole number. Assigned values are rounded (`3.7` becomes `4`). | `0` |
| [`NumberValue`](../reference/classes/number-value.md) | Any number. | `0` |
| [`StringValue`](../reference/classes/string-value.md) | A string. | `""` |
| [`BoolValue`](../reference/classes/bool-value.md) | A boolean. | `false` |
| `ObjectValue` | A reference to an instance. | `nil` |

Their `Value` properties are readable and writable in both Script and LocalScript.

```luau
local coins = Instance.new("IntValue")
coins.Value = 25

local status = Instance.new("StringValue")
status.Value = "ready"

local isVip = Instance.new("BoolValue")
isVip.Value = true
```

Values placed in a `leaderstats` folder on a player are shown on the leaderboard. See [Leaderboards](./leaderboard.md).

## Observing changes

`Changed` and `GetPropertyChangedSignal("Value")` fire after `Value` is assigned. They work on any value object, whether or not it has a parent yet. `Changed` passes the new value. Assigning the value it already holds does not fire them.
