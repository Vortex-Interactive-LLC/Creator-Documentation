---
title: Humanoid
description: Moves a character and tracks its health.
---

## Summary

A `Humanoid` makes the [`Model`](./model.md) it is parented to walk, jump, climb, sit, and take damage. Every player [character](./character.md) has one named `Humanoid`, which moves the character's [`HumanoidRootPart`](./humanoid-root-part.md).

```luau
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(function(character)
		local humanoid = character:WaitForChild("Humanoid")
		humanoid.MaxHealth = 200
		humanoid.Health = 200
		humanoid.Died:Connect(function()
			print(player.Name, "died")
		end)
	end)
end)
```

## Properties

- `Health` - `number` from `0` to `MaxHealth`, the current health. Setting it to `0` kills the humanoid. Defaults to `100`;
- `MaxHealth` - `number` from `0`, the highest `Health` can be. Defaults to `100`;
- `WalkSpeed` - `number` from `0`, the walking speed in studs per second. Defaults to `16`;
- `JumpPower` - `number` from `0`, the upward speed of a jump in studs per second. Defaults to `50`;
- `JumpHeight` - `number` from `0`, the height of a jump in studs, computed from `JumpPower` and `Workspace.Gravity`. Setting it changes `JumpPower`. Defaults to about `6.4`;
- `HipHeight` - `number` from `0`, extra height in studs added to the character's standing height. Defaults to `0`;
- `AutoRotate` - `boolean`, whether the character turns to face the direction it moves. Defaults to `true`;
- `BreakJointsOnDeath` - `boolean`, whether the character's joints break when the humanoid dies. Defaults to `true`;
- `Jump` - `boolean`, set to `true` to make the character jump. Defaults to `false`;
- `Sit` - `boolean`, `true` while the character sits in a [`Seat`](./seat.md). Setting it to `false` makes the character stand up. Setting it to `true` does not seat the character. Defaults to `false`;
- `SeatPart` - [`Seat`](./seat.md) | `nil`, read-only, the seat the character sits in;
- `MoveDirection` - [`Vector3`](../datatypes/vector3.md), read-only, the flat direction the humanoid is walking in, with a length of at most `1`;
- `DisplayDistanceType` - [`Enum.HumanoidDisplayDistanceType`](../globals/enum.md), how the name and health bar above the character are shown. `Viewer` uses the viewing player's distances, `Subject` uses this humanoid's distances, and `None` hides both. Defaults to `Viewer`;
- `NameDisplayDistance` - `number` from `0`, the distance in studs within which the name is shown. Defaults to `100`;
- `HealthDisplayType` - [`Enum.HumanoidHealthDisplayType`](../globals/enum.md), when the health bar is shown: `DisplayWhenDamaged`, `AlwaysOn`, or `AlwaysOff`. Defaults to `DisplayWhenDamaged`;
- `HealthDisplayDistance` - `number` from `0`, the distance in studs within which the health bar is shown. Defaults to `100`;
- `Name`, `ClassName`, `Parent`.

## Methods

- `TakeDamage(amount: number)` - lowers `Health` by `amount`. Does nothing while the character has a [`ForceField`](./force-field.md). Server only;
- `IsDead(): boolean` - returns whether the humanoid is dead;
- `GetState(): Enum.HumanoidStateType` - returns the current state;
- `ChangeState(state: Enum.HumanoidStateType)` - switches the humanoid to `state`;
- `Move(direction: Vector3, relativeToCamera: boolean?)` - walks in `direction`. The vertical part is ignored and the length is limited to `1`. When `relativeToCamera` is `true`, `direction` is turned by the camera's heading. `Vector3.zero` stops. A direction that is not zero cancels `MoveTo`;
- `MoveTo(location: Vector3, part: Part?)` - walks toward `location`. When `part` is given, `location` is relative to `part` and follows it. Ends when the humanoid is within `1` stud of the target on the ground plane, after `8` seconds, when it dies, or when `Move` is called with a direction. Does not jump over obstacles;
- `EquipTool(tool: Tool)` - makes the character hold `tool`. Does nothing if the humanoid is dead. In a `LocalScript`, works only on the local player's character;
- `UnequipTools()` - moves every held tool to the player's [`Backpack`](./backpack.md). In a `LocalScript`, works only on the local player's character;
- `PlayEmote(name: string): boolean` - plays an emote and returns `true`. The names are `Wave`, `Backflip`, `Eevee`, `Sturdy`, `Penguin`, and `Headless`, not case sensitive. Returns `false` for an unknown name, when the humanoid is dead, or when the character is not simulated by the calling side;
- `ApplyDescription(description: HumanoidDescription, verification: Enum.AssetTypeVerification?)` - changes the character's appearance to match `description`, replacing its [`BodyColors`](./body-colors.md), [`Shirt`](./shirt.md), [`Pants`](./pants.md), and [`Accessory`](./accessory.md) items. Raises an error if one accessory is used in more than one property of `description`. Server only;
- `ApplyDescriptionAsync(description: HumanoidDescription, verification: Enum.AssetTypeVerification?)` - the same as `ApplyDescription`;
- `GetAppliedDescription(): HumanoidDescription` - returns a new [`HumanoidDescription`](./humanoid-description.md) of the current appearance;
- `GetAccessories(): { Accessory }` - returns the accessories in the character;
- `AddAccessory(accessory: Accessory)` - moves `accessory` into the character. Server only;
- `RemoveAccessories()` - destroys every accessory in the character. Server only;
- every method of an [`Instance`](./instance.md).

## Signals

- `Died()` - fires when the humanoid dies;
- `HealthChanged(health: number)` - fires when `Health` changes, with the new value;
- `StateChanged(old: Enum.HumanoidStateType, new: Enum.HumanoidStateType)` - fires when the state changes;
- `Running(speed: number)` - fires when the humanoid starts or stops running, with its speed;
- `Jumping(active: boolean)` - fires when the humanoid starts or stops jumping;
- `FreeFalling(active: boolean)` - fires when the humanoid starts or stops falling;
- `Seated(active: boolean, seat: Seat?)` - fires when the character sits down or stands up;
- `MoveToFinished(reached: boolean)` - fires when `MoveTo` ends. `reached` is `true` when the target was reached;
- every signal of an [`Instance`](./instance.md).

## Notes

- A player's character respawns after its humanoid dies;
- A new character can have a `ForceField` from its [`SpawnLocation`](./spawnlocation.md), which blocks `TakeDamage`;
- A player's own controls overwrite `Move` and `MoveTo` on their character. `MoveTo` suits characters the calling side simulates, such as NPCs in a server `Script`.
