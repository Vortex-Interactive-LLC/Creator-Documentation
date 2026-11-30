---
title: TweenInfo
description: Information of a tween
---

<!--
Expanded by CNK (Vortex IG. CNK) on Aug 30th, 2026 based on actual code.
-->

## Summary

A `TweenInfo` sets the timing and easing of a [`Tween`](./tween.md). It is passed to [`TweenService:Create`](../classes/tween-service.md).

```luau
local info = TweenInfo.new(2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true)
```

## Constructors

- `TweenInfo.new(time: number?, easingStyle: Enum.EasingStyle?, easingDirection: Enum.EasingDirection?, repeatCount: number?, reverses: boolean?, delayTime: number?): TweenInfo` - returns a `TweenInfo`. Missing values use the defaults below.

## Properties

- `Time` - `number`, the length of one play in seconds. Defaults to `1`;
- `EasingStyle` - `Enum.EasingStyle`, the easing curve. Defaults to `Quad`;
- `EasingDirection` - `Enum.EasingDirection`, the direction of the easing curve. Defaults to `Out`;
- `RepeatCount` - `number`, how many times the tween repeats after the first play. `-1` repeats forever. Defaults to `0`;
- `Reverses` - `boolean`, whether each play runs back to the start values after reaching the goal. Defaults to `false`;
- `DelayTime` - `number`, the wait in seconds before the tween starts. Defaults to `0`.
