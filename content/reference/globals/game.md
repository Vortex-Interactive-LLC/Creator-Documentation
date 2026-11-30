---
title: game
description: The root of the game tree, which holds every service.
---
<!-- 
Game
Revision 2
Written by Kindtracker on August 29th, 2026
Edited by MtcLuna05 on August 30th, 2026
-->

## Summary

`game` is the root [`Instance`](../classes/instance.md) of the game. Every service, such as `Workspace` and `Players`, is a child of `game`.

```luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

game:BindToClose(function()
	print("server closing")
end)
```

## Methods

- `GetService(name: string): Instance` - returns the service whose class is `name`. Raises an error for an unknown name, and for `"UserInputService"` in a server `Script`;
- `BindToClose(callback: () -> ())` - runs `callback` when the server shuts down. Server only;
- every method of an [`Instance`](../classes/instance.md).

## Notes

- A service can also be read by name, such as `game.Workspace` or `game.Players`;
- The services are `Workspace`, `Players`, `Lighting`, `ReplicatedStorage`, `ServerScriptService`, `ServerStorage`, `StarterGui`, `StarterPack`, `StarterPlayer`, `StarterPlayerScripts`, `StarterCharacterScripts`, and the services listed under classes, such as `TweenService` and `DataStoreService`.
