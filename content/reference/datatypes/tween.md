---
title: Tween
description: An object used to smoothly change properties of an instance over a period of time. Tweens can be used to animate properties such as position, size, transparency, color, and other supported values. Constructed with `TweenService`.
---

<!--
Written by CNK (Vortex IG. CNK) on Aug 30th, 2026 based on actual code.
-->

## Summary

A `Tween` changes properties of an instance over time. [`TweenService:Create`](../classes/tween-service.md) returns one. See the [Tweening guide](../../guides/tweening.md).

```luau
local tween = TweenService:Create(part, TweenInfo.new(1), { Transparency = 1 })
tween.Completed:Connect(function(state)
	print(state)
end)
tween:Play()
```

## Properties

- `Instance` - [`Instance`](../classes/instance.md), read-only, the instance the tween changes;
- `PlaybackState` - `Enum.PlaybackState`, read-only, the current state, such as `Begin`, `Playing`, `Paused`, `Completed`, or `Cancelled`.

## Methods

- `Play()` - starts the tween, or continues it after `Pause`. After `Cancel` or `Completed`, it starts over;
- `Pause()` - stops the tween where it is. `Play` continues it;
- `Cancel()` - stops the tween and leaves the properties at their current values. The next `Play` starts from the beginning.

## Signals

- `Completed(state: Enum.PlaybackState)` - fires when the tween finishes or is cancelled, with `Completed` or `Cancelled`.

## Notes

- Starting a tween on a property that another tween is changing cancels the other tween.
