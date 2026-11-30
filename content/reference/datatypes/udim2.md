---
title: UDim2
description: A two-dimensional size or position made of scale and pixel offset values.
---

## Summary

A `UDim2` is the type of GUI `Size` and `Position`. Each axis is a [`UDim`](./udim.md): a fraction of the parent plus a number of pixels.

```luau
frame.Size = UDim2.new(0.5, 0, 0, 100) --> half the parent's width, 100 pixels tall
frame.Position = UDim2.fromScale(0.5, 0.5)
```

## Constructors

- `UDim2.new(xScale: number, xOffset: number, yScale: number, yOffset: number): UDim2` - returns a `UDim2`;
- `UDim2.new(x: UDim, y: UDim): UDim2` - returns a `UDim2` from two [`UDim`](./udim.md) values;
- `UDim2.fromScale(xScale: number?, yScale: number?): UDim2` - returns a `UDim2` with offsets of `0`;
- `UDim2.fromOffset(xOffset: number?, yOffset: number?): UDim2` - returns a `UDim2` with scales of `0`.

## Properties

- `X`, `Y` - [`UDim`](./udim.md), the horizontal and vertical parts;
- `Width`, `Height` - [`UDim`](./udim.md), the same as `X` and `Y`.

## Methods

- `Lerp(goal: UDim2, alpha: number): UDim2` - returns the `UDim2` `alpha` of the way to `goal`.

## Operators

- `UDim2 + UDim2`, `UDim2 - UDim2` - add or subtract each value;
- `UDim2 == UDim2` - returns whether every value is equal.
