---
title: Signal
description: An object that runs connected functions in a specific way.
---

<!--
Signal
Revision 1.0

Written by TheJustDare on August 30th, 2026
-->

## Summary

A `Signal` is an event of an instance, such as `Part.Touched` or `Players.PlayerAdded`. Functions connected to it run each time it fires, with the event's arguments. Scripts cannot create a `Signal`; use a [`BindableEvent`](../classes/bindable-event.md) for a custom event.

```luau
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	print(player.Name, "joined")
end)

local player = Players.PlayerAdded:Wait()
```

## Methods

- `Connect(callback: (...any) -> ()): Connection` - runs `callback` every time the signal fires and returns a [`Connection`](./connection.md);
- `Once(callback: (...any) -> ()): Connection` - runs `callback` the next time the signal fires only;
- `Wait(): ...any` - yields until the signal fires and returns its arguments.

## Notes

- `Changed`, `GetPropertyChangedSignal`, and `GetAttributeChangedSignal` fire whether or not the instance has a parent.
