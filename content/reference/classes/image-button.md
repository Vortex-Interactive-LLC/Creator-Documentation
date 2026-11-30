---
title: ImageButton
description: A clickable GUI object that displays an image.
---

## Summary

An `ImageButton` is a button that draws an image. It has the properties of an [`ImageLabel`](./image-label.md), always receives input, and darkens while the mouse is over it unless `AutoButtonColor` is `false`.

## Properties

- `AutoButtonColor` - `boolean`, darkens the button while the mouse is over it and while it is pressed. While a `HoverImage` or `PressedImage` is showing, the button is not darkened. Defaults to `true`;
- `HoverImage` - `number`, the image id shown instead of `Image` while the mouse is over the button. `0` keeps showing `Image`. Defaults to `0`;
- `PressedImage` - `number`, the image id shown instead of `Image` while the button is held down. `0` keeps showing `Image`, even when `HoverImage` is set. Defaults to `0`. Both images use the button's `ScaleType`, `ImageRectOffset`, `ImageRectSize`, `SliceCenter` and `ImageColor3`. An image that has not loaded yet is skipped and `Image` shows instead;
- `Modal` - `boolean`, whether a visible button frees the mouse from mouse lock so the player can click it. Defaults to `false`;
- `Active` - `boolean`, defaults to `true`;
- every property of an [`ImageLabel`](./image-label.md).

## Signals

- every signal of a [`Frame`](./frame.md).
