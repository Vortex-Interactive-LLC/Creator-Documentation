---
title: ClickDetector
description: Makes its parent Part or Model respond to mouse clicks.
---

## Summary

A `ClickDetector` inside a [`Part`](./part.md) or [`Model`](./model.md) makes that object clickable. See the [ClickDetectors guide](../../guides/click-detectors.md).

```luau
local detector = Instance.new("ClickDetector")
detector.MaxActivationDistance = 16
detector.Parent = workspace.Door

detector.MouseClick:Connect(function(player)
    print(player.Name, "clicked")
end)
```

## Properties

- `MaxActivationDistance` - `number` from `0`, the furthest distance in studs between the clicking player's character and the clicked point. Defaults to `32`;
- `CursorIcon` - `number`, the asset id of the cursor image shown over the parent. `0` keeps the normal cursor. Defaults to `0`;
- `Name`, `ClassName`, `Parent`.

## Signals

- `MouseClick(player: Player)` - fires when a player presses and releases the left mouse button on the parent;
- `RightMouseClick(player: Player)` - fires when a player presses and releases the right mouse button on the parent;
- `MouseHoverEnter(player: Player)` - fires when a player's cursor moves onto the parent;
- `MouseHoverLeave(player: Player)` - fires when a player's cursor moves off the parent.
