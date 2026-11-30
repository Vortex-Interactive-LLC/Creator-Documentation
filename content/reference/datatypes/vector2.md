---
title: Vector2
description: A two-dimensional vector.
---

## Summary

A `Vector2` holds `X` and `Y`. It represents screen positions and sizes, such as the mouse location and the camera's viewport size.

```luau
local v = Vector2.new(3, 4)
print(v.Magnitude) --> 5
print(v.Unit)      --> 0.6, 0.8
```

## Constructors

- `Vector2.new(x: number?, y: number?): Vector2` - returns a vector. Missing components are `0`.

## Constants

- `Vector2.zero` - `0, 0`;
- `Vector2.one` - `1, 1`;
- `Vector2.xAxis`, `Vector2.yAxis` - `1, 0` and `0, 1`.

## Properties

- `X`, `Y` - `number`, the components. `x` and `y` are the same;
- `Magnitude` - `number`, the length of the vector;
- `Unit` - `Vector2`, the vector with a length of `1` in the same direction. `Vector2.zero` for a zero vector.

## Methods

- `Dot(other: Vector2): number` - returns the dot product;
- `Cross(other: Vector2): number` - returns the 2D cross product, `X * other.Y - Y * other.X`;
- `Lerp(goal: Vector2, alpha: number): Vector2` - returns the vector `alpha` of the way to `goal`;
- `Angle(other: Vector2, signed: boolean?): number` - returns the angle between the vectors in radians. When `signed` is `true`, the angle has the sign of `Cross(other)`;
- `FuzzyEq(other: Vector2, epsilon: number?): boolean` - returns whether each component is within `epsilon` of `other`;
- `Abs(): Vector2`, `Ceil(): Vector2`, `Floor(): Vector2`, `Sign(): Vector2` - apply the math function to each component;
- `Max(...: Vector2): Vector2`, `Min(...: Vector2): Vector2` - return the largest or smallest value of each component.

## Operators

- `Vector2 + Vector2`, `Vector2 - Vector2` - add or subtract each component;
- `Vector2 * Vector2`, `Vector2 / Vector2` - multiply or divide each component;
- `Vector2 * number`, `Vector2 / number` - multiply or divide every component by the number;
- `-Vector2` - negates every component;
- `Vector2 == Vector2` - returns whether every component is equal.
