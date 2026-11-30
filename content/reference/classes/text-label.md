---
title: TextLabel
description: A GUI object that displays text.
---

## Summary

A `TextLabel` is a GUI box that shows text. See [Building GUIs](../../guides/gui.md).

```luau
local label = Instance.new("TextLabel")
label.Text = "Score: 0"
label.TextSize = 24
label.Parent = screenGui
```

## Properties

- `Text` - `string` of up to 2000 characters, the text shown. Defaults to `"Label"`;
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
- every property of a [`Frame`](./frame.md), with a default `Size` of `0, 200, 0, 50`.

## Rich text

Set `RichText` to `true` to style parts of `Text` with tags:

| Tag | Effect |
|---|---|
| `<b>...</b>` | bold. Drawn by overlaying the text with a slight offset, since the fonts have no bold weight |
| `<i>...</i>` | italic |
| `<u>...</u>` | underline |
| `<s>...</s>` | strikethrough |
| `<font color="#FFD54A">...</font>` | color, as `#RGB`, `#RRGGBB` or `rgb(255, 213, 74)` |
| `<font size="30">...</font>` | size in pixels |
| `<br/>` | line break |

```luau
label.RichText = true
label.Text = 'Cost <font color="#FFD54A"><b>2,400</b></font> coins'
```

Tags can be nested. `&lt;`, `&gt;`, `&amp;`, `&quot;` and `&apos;` write the characters themselves, and a `<` that does not start a known tag is shown as it is. A closing tag also closes any tag opened inside it. The text outline from `UIStroke`, `TextBounds` and `AutomaticSize` follow `<font size>` and `<i>`. Bold is drawn as an overlay, so it does not widen the text or its outline. `RichText` does nothing on a `TextBox`.

## Signals

- every signal of a [`Frame`](./frame.md).
