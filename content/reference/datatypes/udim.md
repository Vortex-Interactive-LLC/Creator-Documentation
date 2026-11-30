---
title: UDim
description: A one-dimensional size made of a scale and a pixel offset.
---

## Summary

A `UDim` describes one dimension of a GUI size or position as a fraction of the parent (`Scale`) plus a number of pixels (`Offset`). Two of them make a [`UDim2`](./udim2.md).

```luau
local half = UDim.new(0.5, 10) -- half the parent, plus 10 pixels
print(half.Scale, half.Offset) --> 0.5 10
```

## Constructors

- `UDim.new(scale: number?, offset: number?): UDim` - returns a `UDim`. Missing values are `0`.

## Properties

- `Scale` - `number`, the fraction of the parent's size;
- `Offset` - `number`, the number of pixels.

## Operators

- `UDim + UDim`, `UDim - UDim` - add or subtract `Scale` and `Offset`;
- `UDim == UDim` - returns whether both values are equal.
