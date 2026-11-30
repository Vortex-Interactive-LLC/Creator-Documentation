---
title: CanvasGroup
description: A frame that fades itself and everything inside it with one property.
---

## Summary

A `CanvasGroup` is a [`Frame`](./frame.md) with one extra property, `GroupTransparency`. Setting it fades the group's background, its images, its text, its strokes and every object inside it together, so one [`Tween`](./tween-service.md) can fade a whole menu. See [Building GUIs](../../guides/gui.md).

```luau
local TweenService = game:GetService("TweenService")

local menu = Instance.new("CanvasGroup")
menu.Size = UDim2.new(0, 300, 0, 200)
menu.GroupTransparency = 1
menu.Parent = screenGui

TweenService:Create(menu, TweenInfo.new(0.4), {GroupTransparency = 0}):Play()
```

## Properties

- `GroupTransparency` - `number` from `0` to `1`, where `0` shows the group normally and `1` hides all of it. It stacks with the group's own `BackgroundTransparency`, with `GroupTransparency` of any `CanvasGroup` it sits inside, and with each child's own transparency. Defaults to `0`;
- everything a [`Frame`](./frame.md) has, including `Position`, `Size`, `Rotation`, `ClipsDescendants`, `AutomaticSize`, the `Absolute` properties and the input signals;
- `Name`, `ClassName`, `Parent`.

## Notes

- Each object inside the group is faded on its own, not flattened into one layer first. Where two translucent children overlap, the one underneath still shows through the one on top. Children that do not overlap fade as if flattened;
- A faded object still receives clicks while `Visible` is `true`.
