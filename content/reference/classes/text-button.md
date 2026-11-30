---
title: TextButton
description: A clickable GUI object that displays text.
---

## Summary

A `TextButton` is a clickable GUI box that shows text. It has the text properties of a [`TextLabel`](./text-label.md) and always receives input.

```luau
local button = Instance.new("TextButton")
button.Text = "Play"
button.Parent = screenGui

button.MouseButton1Click:Connect(function()
    print("clicked")
end)
```

## Properties

- `Text` - `string` of up to 2000 characters, the text shown. Defaults to `"Button"`;
- `TextColor3` - [`Color3`](../datatypes/color3.md), the text color. Defaults to `28, 28, 28` in RGB;
- `TextSize` - `number`, the text height in pixels. Defaults to `14`;
- `TextTransparency` - `number`, the transparency of the text, where `1` is invisible. Defaults to `0`;
- `TextScaled` - `boolean`, whether the text is sized to fill the box, ignoring `TextSize`. Defaults to `false`;
- `TextWrapped` - `boolean`, whether text that is too wide continues on the next line. Defaults to `false`;
- `RichText` - `boolean`, whether `Text` is read as markup. See [Rich text](./text-label.md#rich-text). Defaults to `false`;
- `TextStrokeColor3` - [`Color3`](../datatypes/color3.md), the color of a 1 pixel outline around the text. A [`UIStroke`](./ui-stroke.md) draws a thicker one. Defaults to black;
- `TextStrokeTransparency` - `number`, the transparency of the outline. `1` draws no outline. Defaults to `1`;
- `TextTruncate` - [`Enum.TextTruncate`](../globals/enum.md). `AtEnd` cuts text that does not fit and ends it with an ellipsis. Wrapped text is cut after the last row that fits. Defaults to `None`;
- `TextBounds` - [`Vector2`](../datatypes/vector2.md), read-only, the size in pixels of the text as drawn. It is `0, 0` for empty or `TextScaled` text, and until fonts load;
- `TextXAlignment` - [`Enum.TextXAlignment`](../globals/enum.md), the horizontal alignment. Defaults to `Center`;
- `TextYAlignment` - [`Enum.TextYAlignment`](../globals/enum.md), the vertical alignment. Defaults to `Center`;
- `Font` - [`Enum.Font`](../globals/enum.md), the font. Defaults to `Figtree`;
- `AutoButtonColor` - `boolean`, whether the button darkens while the mouse is over it and while it is pressed. Defaults to `true`;
- `Modal` - `boolean`, whether a visible button frees the mouse from mouse lock so the player can click it. Defaults to `false`;
- every property of a [`Frame`](./frame.md), with a default `Size` of `0, 200, 0, 50`, a default `BackgroundColor3` of `163, 162, 165` in RGB, and `Active` set to `true`.

## Signals

- every signal of a [`Frame`](./frame.md).
