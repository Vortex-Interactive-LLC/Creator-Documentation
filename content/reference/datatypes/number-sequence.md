---
title: NumberSequence
description: A number that changes along a line, defined by keypoints.
---

## Summary

A `NumberSequence` blends between numbers from `0` to `1` along a line. It is made of [`NumberSequenceKeypoint`](#numbersequencekeypoint)s, and it is the type of the `Transparency` property of a gradient.

```luau
local fade = NumberSequence.new({
	NumberSequenceKeypoint.new(0, 0),
	NumberSequenceKeypoint.new(0.7, 0),
	NumberSequenceKeypoint.new(1, 1),
})
```

## Constructors

- `NumberSequence.new(value: number): NumberSequence` - returns one number all the way along;
- `NumberSequence.new(value0: number, value1: number): NumberSequence` - returns a blend from `value0` to `value1`;
- `NumberSequence.new(keypoints: { NumberSequenceKeypoint }): NumberSequence` - returns a sequence of 2 to 20 keypoints. The first must be at time `0`, the last at time `1`, and times must not go backwards.

## Properties

- `Keypoints` - `{ NumberSequenceKeypoint }`, the keypoints in time order.

## Methods

- `Lerp(goal: NumberSequence, alpha: number): NumberSequence` - blends keypoint by keypoint when both have the same number of keypoints. Otherwise it returns `self` below `alpha` of `0.5` and `goal` from there.


## Operators

- `NumberSequence == NumberSequence` - returns whether every keypoint is equal.

## NumberSequenceKeypoint

- `NumberSequenceKeypoint.new(time: number, value: number?, envelope: number?): NumberSequenceKeypoint` - returns a keypoint. `value` and `envelope` default to `0`;
- `Time` - `number` from `0` to `1`, the position of the keypoint;
- `Value` - `number`, the value at `Time`;
- `Envelope` - `number`, the random variation around `Value`. GUI gradients ignore it.
