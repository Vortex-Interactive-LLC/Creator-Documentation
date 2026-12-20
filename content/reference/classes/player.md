---
title: Player
description: A player connected to the game.
---

## Summary

A `Player` represents one connected player. Players are children of the [`Players`](./players.md) service. In a `LocalScript`, `Players.LocalPlayer` is the player the script runs for.

```luau
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	print(player.Name, player.UserId)
	player.Chatted:Connect(function(message)
		print(player.Name, "said", message)
	end)
end)
```

## Properties

- `Name` - `string`, the player's username;
- `DisplayName` - `string`, read-only, the player's display name;
- `UserId` - `number`, read-only, the player's user id;
- `Character` - [`Model`](./model.md) | `nil`, read-only, the player's current [character](./character.md);
- `Team` - [`Team`](./team.md) | `nil`, the team the player is on. Players with no team are neutral;
- `TeamColor` - [`Color3`](../datatypes/color3.md), the color of the player's team. Setting it moves the player to the team with that color, or makes them neutral when none matches;
- `Neutral` - `boolean`, `true` when the player is on no team. Setting it to `true` removes the player from their team;
- `NameDisplayDistance` - `number` from `0`, how far away in studs this player sees other characters' names, when their humanoid's `DisplayDistanceType` is `Viewer`. Defaults to `100`;
- `HealthDisplayDistance` - `number` from `0`, the same for health bars. Defaults to `100`;
- `ClassName`, `Parent`.

## Methods

- `Kick(reason: string?)` - disconnects the player and shows them `reason`. In a `LocalScript`, only the local player can be kicked;
- `GetMouse(): Mouse` - returns the player's [`Mouse`](./mouse.md). Works only on the local player in a `LocalScript`;
- `Move(direction: Vector3, relativeToCamera: boolean?)` - makes the character walk, the same as [`Humanoid:Move`](./humanoid.md). Does nothing when the player has no character;
- `Destroy()` - sets `Parent` to `nil`;
- every method of an [`Instance`](./instance.md).

## Signals

- `CharacterAdded(character: Model)` - fires when the player's character spawns;
- `CharacterRemoving(character: Model)` - fires before the player's character is removed;
- `Chatted(message: string)` - fires on the server when the player sends a chat message. `message` is the filtered text other players see, so blocked words arrive as `#` characters;
- every signal of an [`Instance`](./instance.md).

## Notes

- A player holds a [`Backpack`](./backpack.md) named `Backpack`, and on the player's own client a [`PlayerGui`](./player-gui.md) named `PlayerGui`;
- A `Player` cannot be made archivable, and `Clone` copies it anyway.
