---
title: UserInputService
description: A service for receiving keyboard and mouse input in LocalScripts.
---

## Summary

`UserInputService` reports keyboard and mouse input on the local player's client. It is used from a `LocalScript`; `game:GetService("UserInputService")` raises an error in a server `Script`. See the [User Input guide](../../guides/user-input.md).

```luau
local UserInputService = game:GetService("UserInputService")

UserInputService.InputBegan:Connect(function(input, gameProcessedEvent)
	if gameProcessedEvent then
		return
	end
	if input.KeyCode == Enum.KeyCode.R then
		print("R pressed")
	end
end)
```

## Properties

- `KeyboardEnabled`, `MouseEnabled` - `boolean`, read-only, always `true`;
- `TouchEnabled`, `GamepadEnabled` - `boolean`, read-only, always `false`;
- `MouseBehavior` - [`Enum.MouseBehavior`](../globals/enum.md). `LockCenter` hides the cursor and keeps it in the middle of the window, and `LockCurrentPosition` keeps it where it is. Defaults to `Default`;
- `MouseIconEnabled` - `boolean`, whether the cursor is drawn. Defaults to `true`;
- `Name`, `ClassName`, `Parent`.

## Methods

- `IsKeyDown(keyCode: Enum.KeyCode): boolean` - returns whether a keyboard key is held. Returns `false` for mouse buttons;
- `GetMouseLocation(): Vector2` - returns the cursor position in pixels;
- `GetMouseDelta(): Vector2` - returns how far the mouse moved in pixels since the last frame. Returns `0, 0` while `MouseBehavior` is `Default` and while a `Modal` button is on screen;
- `SetClipboardText(text: string): boolean` - copies `text` to the clipboard and returns `true`. Returns `false` when the window is not focused, `text` is longer than 256 KB, or the last copy was less than half a second ago.

## Signals

- `InputBegan(input: InputObject, gameProcessedEvent: boolean)` - fires when a key or mouse button is pressed. `gameProcessedEvent` is `true` when the game already handled the input, such as a click on a GUI button. Mouse buttons have `KeyCode` `Unknown`. See [`InputObject`](../datatypes/input-object.md);
- `InputEnded(input: InputObject, gameProcessedEvent: boolean)` - fires when a key or mouse button is released;
- `InputChanged(input: InputObject, gameProcessedEvent: boolean)` - fires when the mouse moves. `input.Delta` is how far the cursor moved;
- `TextBoxFocused(textBox: TextBox)` - fires when a [`TextBox`](./text-box.md) gains focus;
- `TextBoxFocusReleased(textBox: TextBox)` - fires when a `TextBox` loses focus;
- `ClipboardPasted(text: string)` - fires when the player pastes text into a `TextBox`;
- `WindowFocused()` - fires when the game window gains focus;
- `WindowFocusReleased()` - fires when the game window loses focus.

## Notes

- The input signals fire for both processed and unprocessed input;
- While a `TextBox` has focus, typed keys are not reported.
