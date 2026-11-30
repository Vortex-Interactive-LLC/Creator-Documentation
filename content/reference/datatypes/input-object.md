---
title: InputObject
description: Describes one client input delivered by UserInputService.
---

## Summary

An `InputObject` describes one keyboard or mouse input. [`UserInputService`](../classes/user-input-service.md) signals and GUI `Input` signals pass one. Scripts cannot create it.

```luau
local UserInputService = game:GetService("UserInputService")

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then
		return
	end
	if input.KeyCode == Enum.KeyCode.E then
		print("E pressed")
	elseif input.UserInputType == Enum.UserInputType.MouseButton1 then
		print("left click at", input.Position)
	end
end)
```

## Properties

- `KeyCode` - `Enum.KeyCode`, the key. Mouse input has `Unknown`;
- `UserInputType` - `Enum.UserInputType`, the kind of input, such as `Keyboard`, `MouseButton1`, `MouseButton2`, or `MouseMovement`;
- `UserInputState` - `Enum.UserInputState`, the stage of the input: `Begin`, `Change`, `End`, or `Cancel`;
- `Position` - [`Vector3`](./vector3.md), the cursor position in pixels for mouse input. `0, 0, 0` for keyboard input;
- `Delta` - [`Vector3`](./vector3.md), how far the mouse moved, for mouse movement.

## Notes

- Touch and gamepad input are not supported.
