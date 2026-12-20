---
title: Teams
description: A service that holds the teams of a game.
---

## Summary

`Teams` holds the [`Team`](./team.md) objects of a game. Players who join are put on the `AutoAssignable` team with the fewest players. With no such team, players stay neutral.

```luau
local Teams = game:GetService("Teams")

local red = Instance.new("Team")
red.Name = "Red"
red.TeamColor = Color3.fromRGB(196, 40, 28)
red.Parent = Teams

local blue = Instance.new("Team")
blue.Name = "Blue"
blue.TeamColor = Color3.fromRGB(13, 105, 172)
blue.Parent = Teams
```

## Methods

- `GetTeams(): {Team}` - returns every [`Team`](./team.md) in the service;
- every method of an [`Instance`](./instance.md).

## Notes

- Give each team its own `TeamColor`. A player's `TeamColor` and a spawn's `TeamColor` are matched by color;
- The leaderboard lists players grouped under their team, in the order the teams sit in `Teams`.
