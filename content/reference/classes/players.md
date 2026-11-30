---
title: Players
description: A container that holds all currently connected players as Player objects.
---

## Summary

`Players` holds a [`Player`](./player.md) for each connected player.

```luau
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	print(player.Name, "joined")
end)

for _, player in Players:GetPlayers() do
	print(player.Name)
end
```

## Properties

- `LocalPlayer` - [`Player`](./player.md) | `nil`, read-only, the player a `LocalScript` runs for. `nil` on the server;
- `RespawnTime` - `number`, how many seconds a player waits after dying before their character respawns. Defaults to `5`;
- `Name`, `ClassName`, `Parent`.

## Methods

- `GetPlayers(): { Player }` - returns the connected players;
- `GetPlayerByUserId(userId: number): Player?` - returns the connected player with `userId`, or `nil`;
- `GetPlayerFromCharacter(character: Model): Player?` - returns the player whose `Character` is `character`, or `nil`;
- `GetNameFromUserIdAsync(userId: number): string` - returns the username of `userId`. Yields;
- `GetUserIdFromNameAsync(name: string): number` - returns the user id of `name`. Yields;
- `GetHumanoidDescriptionFromUserIdAsync(userId: number): HumanoidDescription` - returns the outfit of `userId` as a [`HumanoidDescription`](./humanoid-description.md). Raises an error if the user does not exist. Server only. Yields;
- `CreateHumanoidModelFromUserIdAsync(userId: number): Model` - returns a new character model wearing the outfit of `userId`, named after the user and with no parent. Server only. Yields;
- every method of an [`Instance`](./instance.md).

## Signals

- `PlayerAdded(player: Player)` - fires when a player joins;
- `PlayerRemoving(player: Player)` - fires when a player leaves.

## Notes

- `Players[name]` returns the player named `name`;
- The player that fired a [`RemoteEvent`](./remote-event.md) is the first argument of its `OnServerEvent` handlers.
