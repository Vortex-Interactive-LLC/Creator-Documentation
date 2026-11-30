---
title: ColorSequence
description: A color that changes along a line, defined by keypoints.
---

## Summary

A `ColorSequence` blends between colors from `0` to `1` along a line. It is made of [`ColorSequenceKeypoint`](#colorsequencekeypoint)s, and it is the type of the `Color` property of a gradient.

```luau
local sequence = ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 200, 60)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 90, 30)),
})
```

## Constructors

- `ColorSequence.new(color: Color3): ColorSequence` - returns one color all the way along;
- `ColorSequence.new(color0: Color3, color1: Color3): ColorSequence` - returns a blend from `color0` to `color1`;
- `ColorSequence.new(keypoints: { ColorSequenceKeypoint }): ColorSequence` - returns a sequence of 2 to 20 keypoints. The first must be at time `0`, the last at time `1`, and times must not go backwards.

## Properties

- `Keypoints` - `{ ColorSequenceKeypoint }`, the keypoints in time order.

## Methods

- `Lerp(goal: ColorSequence, alpha: number): ColorSequence` - blends keypoint by keypoint when both have the same number of keypoints. Otherwise it returns `self` below `alpha` of `0.5` and `goal` from there.


## Operators

- `ColorSequence == ColorSequence` - returns whether every keypoint is equal.

## ColorSequenceKeypoint

- `ColorSequenceKeypoint.new(time: number, color: Color3): ColorSequenceKeypoint` - returns a keypoint;
- `Time` - `number` from `0` to `1`, the position of the keypoint;
- `Value` - [`Color3`](./color3.md), the color at `Time`.
