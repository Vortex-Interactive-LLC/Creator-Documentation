---
title: TweenService
description: A service that animates properties over time.
---
<!-- 
TweenService
Written by CNK on August 30th, 2026.
-->

## Summary

`TweenService` creates a [`Tween`](../datatypes/tween.md) that changes properties of an instance from their current values to goal values over time. See the [Tweening guide](../../guides/tweening.md).

```luau
local TweenService = game:GetService("TweenService")

local part = workspace.Door
local info = TweenInfo.new(2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
local tween = TweenService:Create(part, info, {
	Position = part.Position + Vector3.new(0, 10, 0),
	Color = Color3.fromRGB(255, 100, 0),
})
tween:Play()
```

## Methods

- `Create(instance: Instance, info: TweenInfo?, goals: { [string]: any }): Tween` - returns a tween that moves each property named in `goals` to its value. The tween does not start until `Play` is called. `info` defaults to `TweenInfo.new()`. See [`TweenInfo`](../datatypes/tween-info.md).

## Notes

- `Create` raises an error if a property in `goals` does not exist, is read-only, or has a goal value of a different type;
- Numbers, `Vector3`, `Color3`, `UDim`, `UDim2`, and `CFrame` values change smoothly. Other values change to the goal when the tween ends.
