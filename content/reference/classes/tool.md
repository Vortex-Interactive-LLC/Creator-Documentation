---
title: Tool
description: An item a player can hold.
---

## Summary

A `Tool` is an item a character can hold. It is held while its parent is a character, and stored while its parent is the player's [`Backpack`](./backpack.md). Tools in [`StarterPack`](./starter-pack.md) are given to every player. A `Tool` is a [`Model`](./model.md). See the [Tools & the Backpack guide](../../guides/tools-and-backpack.md).

```luau
local tool = Instance.new("Tool")
tool.Name = "Sword"
tool.Parent = game:GetService("StarterPack")

tool.Activated:Connect(function()
    print("used")
end)
```

## Properties

- `CanBeDropped` - `boolean`. It is saved but has no effect, since tools cannot be dropped. Defaults to `true`;
- `RequiresHandle` - `boolean`. It is saved but has no effect. Defaults to `true`;
- `ToolTip` - `string`, the text shown when hovering the tool in the hotbar. Defaults to `""`;
- `TextureId` - `number`, the asset id of the hotbar icon. `0` shows the tool's name. Defaults to `0`;
- `Enabled` - `boolean`, whether the tool can be activated. Defaults to `true`;
- `ManualActivationOnly` - `boolean`, whether only `Activate` activates the tool, instead of a click. Defaults to `false`;
- `Grip` - [`CFrame`](../datatypes/cframe.md), the position and rotation of the handle in the hand. Defaults to the identity `CFrame`;
- `GripPos`, `GripRight`, `GripUp`, `GripForward` - [`Vector3`](../datatypes/vector3.md), the position and direction vectors of `Grip`;
- `Name`, `ClassName`, `Parent`.

## Methods

- `Activate()` - activates the tool as if the holder had clicked;
- `Deactivate()` - ends the activation.

## Signals

- `Equipped()` - fires when the tool moves into a character;
- `Unequipped()` - fires when the tool moves out of a character;
- `Activated()` - fires when the holder clicks while the tool is held, or `Activate` is called;
- `Deactivated()` - fires when the holder releases the click, or `Deactivate` is called.

## Notes

- A part named `Handle` inside the tool is moved to the character's right arm while the tool is held, and does not collide.
