---
title: Character
description: The Model that represents a player in the world.
---

## Summary

A character is a [`Model`](./model.md) that Vortex builds for each player when they spawn and puts in the `Workspace`. `Player.Character` refers to it. It is not a separate class: `ClassName` is `"Model"`.

```luau
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(function(character)
		local humanoid = character:WaitForChild("Humanoid")
		humanoid.WalkSpeed = 24
	end)
end)
```

## Contents

A character holds:

- `Humanoid` - the [`Humanoid`](./humanoid.md) that moves the character and tracks its health;
- `HumanoidRootPart` - an invisible [`Part`](./part.md) of size `2, 2, 1`. It is the `PrimaryPart` and the root of the character's assembly. See [`HumanoidRootPart`](./humanoid-root-part.md);
- `Head`, `Torso`, `Left Arm`, `Right Arm`, `Left Leg`, `Right Leg` - [`MeshPart`](./mesh-part.md) limbs, each joined to `HumanoidRootPart` by a [`Weld`](./weld.md) inside it. They have `CanCollide` set to `false` and `Massless` set to `true`;
- `Body Colors` - the [`BodyColors`](./body-colors.md) of the avatar;
- the avatar's [`Shirt`](./shirt.md), [`Pants`](./pants.md), and [`Accessory`](./accessory.md) items, when it has them;
- `Health` - a `Script` that regenerates health, unless [`StarterCharacterScripts`](./starter-character-scripts.md) has a child named `Health`;
- a copy of every archivable child of [`StarterCharacterScripts`](./starter-character-scripts.md);
- a [`ForceField`](./force-field.md), when the [`SpawnLocation`](./spawnlocation.md) has a `Duration` above `0`. It is removed after `Duration` seconds.

## Notes

- The character's `Name` is the player's `Name`;
- `Player.CharacterAdded` fires when a character spawns, and `Player.CharacterRemoving` fires before it is removed. When the `Humanoid` dies, the player respawns with a new character;
- The character's owning player simulates its physics. A server `Script` can move it with `PivotTo` or `MoveTo`, or by setting the `CFrame` or `Position` of `HumanoidRootPart`.
