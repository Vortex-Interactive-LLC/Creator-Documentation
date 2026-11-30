---
title: Humanoids & Characters
description: Read and change a player's health, speed, and position from a script.
---

## Summary

Each player's body in the world is a [character](../reference/classes/character.md): a `Model` with a [`Humanoid`](../reference/classes/humanoid.md) that holds its health and movement settings. Get it from `player.Character`, or from the `CharacterAdded` signal. See [Players Joining & Leaving](./player-events.md).

```luau
-- Script
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(function(character)
		local humanoid = character:WaitForChild("Humanoid")
		local root = character:WaitForChild("HumanoidRootPart")
		print(player.Name, humanoid.Health, root.Position)
	end)
end)
```

A character holds `Humanoid`, `HumanoidRootPart`, the body parts `Head`, `Torso`, `Left Arm`, `Right Arm`, `Left Leg`, and `Right Leg`, and the avatar's clothing and accessories. See [`Character`](../reference/classes/character.md).

## Health

A new character has `Health` and `MaxHealth` of `100`. Setting `Health` to `0` kills the character, and the player respawns after `Players.RespawnTime` seconds.

```luau
humanoid.Health = 50
humanoid:TakeDamage(20) --> 30 left
humanoid.Health = 0 --> dies
```

`TakeDamage` works only in a server `Script`, and does nothing while the character has a [`ForceField`](../reference/classes/force-field.md). A character that spawns on a [`SpawnLocation`](../reference/classes/spawnlocation.md) gets a `ForceField` for its `Duration`, `3` seconds by default. Setting `Health` directly is not blocked.

```luau
humanoid.Died:Connect(function()
	print("died")
end)

humanoid.HealthChanged:Connect(function(health)
	print("health is now", health)
end)
```

## Movement settings

| Property | Default |
| --- | --- |
| `WalkSpeed` | `16` |
| `JumpPower` | `50` |
| `JumpHeight` | about `6.4` |
| `HipHeight` | `0` |
| `AutoRotate` | `true` |

```luau
humanoid.WalkSpeed = 30
humanoid.JumpPower = 80
```

[`StarterPlayer`](../reference/classes/starter-player.md) sets the starting `WalkSpeed` and `JumpPower` of every new character.

## Moving a character

A server `Script` moves a character with `PivotTo` or `MoveTo`, or by setting the `CFrame` of its root part. A rotated `CFrame` also turns it.

```luau
character:PivotTo(CFrame.new(0, 10, 0) * CFrame.Angles(0, math.rad(90), 0))
character:MoveTo(Vector3.new(0, 10, 0))
root.CFrame = CFrame.new(0, 10, 0)
```

## Holding tools

`humanoid:EquipTool(tool)` and `humanoid:UnequipTools()` move tools between the backpack and the character. See [Tools & the Backpack](./tools-and-backpack.md).
