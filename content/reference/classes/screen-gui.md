---
title: ScreenGui
description: The root of an on-screen interface.
---

## Summary

A `ScreenGui` holds GUI objects that are drawn over the game. Place one in `StarterGui` and each player receives a copy in their [`PlayerGui`](./player-gui.md). See [Building GUIs](../../guides/gui.md).

```luau
local screenGui = Instance.new("ScreenGui")
screenGui.Parent = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")
```

## Properties

- `Enabled` - `boolean`, whether anything inside it is drawn. Defaults to `true`;
- `DisplayOrder` - `number`, the drawing order among `ScreenGui` objects. Higher values are drawn on top and receive input first. Defaults to `0`;
- `ZIndexBehavior` - [`Enum.ZIndexBehavior`](../globals/enum.md). `Sibling` compares the `ZIndex` of objects that share a parent, and `Global` compares the `ZIndex` of every object in the `ScreenGui`. Defaults to `Sibling`;
- `ResetOnSpawn` - `boolean`, whether the player's copy is replaced with a new copy from `StarterGui` each time their character respawns. Defaults to `true`;
- `AbsolutePosition`, `AbsoluteSize` - [`Vector2`](../datatypes/vector2.md), read-only, the position and size on screen in pixels;
- `Name`, `ClassName`, `Parent`.
