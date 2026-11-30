---
title: TextBox
description: A GUI object the player can type into.
---

## Summary

A `TextBox` is a GUI box the player can click and type into. It has the text properties of a [`TextLabel`](./text-label.md).

```luau
local box = Instance.new("TextBox")
box.PlaceholderText = "Enter a code"
box.Text = ""
box.Parent = screenGui

box.FocusLost:Connect(function(enterPressed)
    if enterPressed then
        print("submitted", box.Text)
    end
end)
```

## Properties

- `Text` - `string` of up to 2000 characters, the text in the box. It changes as the player types. Defaults to `"TextBox"`;
- `PlaceholderText` - `string`, shown in `PlaceholderColor3` while `Text` is empty. Defaults to `""`;
- `PlaceholderColor3` - [`Color3`](../datatypes/color3.md), the color of `PlaceholderText`. Defaults to `178, 178, 178` in RGB;
- `ClearTextOnFocus` - `boolean`, whether `Text` is cleared when the box gains focus. Defaults to `true`;
- `MultiLine` - `boolean`, whether Enter adds a new line instead of ending the edit. Defaults to `false`;
- `TextEditable` - `boolean`, whether the box can be focused. Defaults to `true`;
- `CursorPosition` - `number`, the position of the cursor in `Text`, counting from `1` for the position before the first character. `-1` when the box does not have focus;
- `SelectionStart` - `number`, the position where the selection started, or `-1` when no text is selected;
- every text property of a [`TextLabel`](./text-label.md), from `TextColor3` to `Font`. `RichText` has no effect on a `TextBox`;
- every property of a [`Frame`](./frame.md), with a default `Size` of `0, 200, 0, 50`.

## Methods

- `CaptureFocus()` - puts the cursor in the box as if the player had clicked it, including clearing `Text` when `ClearTextOnFocus` is `true`. `Focused` fires. Does nothing if the box cannot be focused (hidden, not editable, in the world, or rotated). Any other box that had focus loses it first;
- `ReleaseFocus(submitted: boolean?)` - takes focus away. `submitted` is optional and defaults to `false`; it is the `enterPressed` value that `FocusLost` receives. Does nothing if the box does not have focus;
- `IsFocused(): boolean` - returns `true` while this box has focus. It reflects the state as of the last frame, so right after `CaptureFocus()` it can still be `false`.

## Signals

- `Focused()` - fires when the box gains focus;
- `FocusLost(enterPressed: boolean)` - fires when the box loses focus. `enterPressed` is `true` only when a single-line box was ended with Enter. Clicking elsewhere or pressing Escape gives `false`;
- every signal of a [`Frame`](./frame.md).

## Notes

- While a box has focus, typing does not move the character or trigger keybinds, and `UserInputService` does not report the keys;
- `Text` changes reach scripts about a frame after the player types;
- A `TextBox` inside a `BillboardGui` or `SurfaceGui`, or one that is rotated or inside a rotated object, cannot be focused.
