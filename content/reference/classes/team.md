---
title: Team
description: A group of players, such as one side of a match.
---

## Summary

A `Team` is a child of the [`Teams`](./teams.md) service. Players on a team spawn at the [`SpawnLocation`](./spawnlocation.md)s that match its `TeamColor`.

```luau
local Players = game:GetService("Players")
local Teams = game:GetService("Teams")

local red = Teams:GetTeams()[1]
red.PlayerAdded:Connect(function(player)
	print(player.Name, "joined", red.Name)
end)

Players.PlayerAdded:Connect(function(player)
	player.Team = red
end)
```

## Properties

- `TeamColor` - [`Color3`](../datatypes/color3.md), the color that identifies the team. Defaults to grey;
- `AutoAssignable` - `boolean`, whether joining players can be put on this team automatically. Defaults to `true`;
- every property of an [`Instance`](./instance.md).

## Methods

- `GetPlayers(): {Player}` - returns the players on the team;
- every method of an [`Instance`](./instance.md).

## Signals

- `PlayerAdded(player: Player)` - fires when a player joins the team;
- `PlayerRemoved(player: Player)` - fires when a player leaves the team;
- every signal of an [`Instance`](./instance.md).

## Notes

- Removing or destroying a team makes its players neutral.
