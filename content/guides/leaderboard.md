---
title: Leaderboards
description: Learn how to create and update player leaderboards using leaderstats.
---

## Summary

The built-in leaderboard lists every player and their stats. A player's stats are the value objects in a `Folder` named `leaderstats` inside their [`Player`](../reference/classes/player.md).

## Adding stats

```luau
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	local leaderstats = Instance.new("Folder")
	leaderstats.Name = "leaderstats"
	leaderstats.Parent = player

	local cash = Instance.new("IntValue")
	cash.Name = "Cash"
	cash.Value = 50
	cash.Parent = leaderstats
end)
```

Each value object becomes a column named after it. [`IntValue`](../reference/classes/int-value.md), [`NumberValue`](../reference/classes/number-value.md), [`StringValue`](../reference/classes/string-value.md), and [`BoolValue`](../reference/classes/bool-value.md) are shown.

## Updating stats

Setting `Value` updates the leaderboard for every player.

```luau
player.leaderstats.Cash.Value += 10
```
