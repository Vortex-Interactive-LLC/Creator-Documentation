---
title: Vector3
description: A 3D vector of three numbers.
---

<!-- 
Vector3
Revision 1

Written by Kindtracker on August 28th, 2026

Revision 2

Written by CNK (Vortex IG. CNK) on Aug 30th, 2026 based on actual code.
-->

## Summary

A `Vector3` holds `X`, `Y`, and `Z`. It represents positions, directions, sizes, and velocities. A `Vector3` cannot be changed after it is created; operations return a new one.

```luau
local a = Vector3.new(1, 2, 3)
local b = Vector3.new(4, 5, 6)

print(a + b) --> 5, 7, 9
print(a:Dot(b)) --> 32
print((b - a).Magnitude)
```

## Constructors

- `Vector3.new(x: number?, y: number?, z: number?): Vector3` - returns a vector. Missing components are `0`;
- `Vector3.FromAxis(axis: Enum.Axis): Vector3` - returns the unit vector along `axis`;
- `Vector3.FromNormalId(normal: Enum.NormalId): Vector3` - returns the unit vector out of the face `normal`.

## Constants

- `Vector3.zero` - `0, 0, 0`;
- `Vector3.one` - `1, 1, 1`;
- `Vector3.xAxis`, `Vector3.yAxis`, `Vector3.zAxis` - `1, 0, 0`, `0, 1, 0`, and `0, 0, 1`.

## Properties

- `X`, `Y`, `Z` - `number`, the components;
- `Magnitude` - `number`, the length of the vector;
- `Unit` - `Vector3`, the vector with a length of `1` in the same direction. `Vector3.zero` for a zero vector.

## Methods

- `Dot(other: Vector3): number` - returns the dot product;
- `Cross(other: Vector3): Vector3` - returns the cross product;
- `Lerp(goal: Vector3, alpha: number): Vector3` - returns the vector `alpha` of the way to `goal`;
- `Angle(other: Vector3, axis: Vector3?): number` - returns the angle between the vectors in radians. With `axis`, the angle is signed around it;
- `FuzzyEq(other: Vector3, epsilon: number?): boolean` - returns whether each component is within `epsilon` of `other`, scaled by its size. `epsilon` defaults to `0.00001`;
- `Abs(): Vector3`, `Ceil(): Vector3`, `Floor(): Vector3`, `Sign(): Vector3` - apply the math function to each component;
- `Max(...: Vector3): Vector3`, `Min(...: Vector3): Vector3` - return the largest or smallest value of each component.

## Operators

- `Vector3 + Vector3`, `Vector3 - Vector3` - add or subtract each component;
- `Vector3 * Vector3`, `Vector3 / Vector3` - multiply or divide each component;
- `Vector3 * number`, `Vector3 / number` - multiply or divide every component by the number;
- `-Vector3` - negates every component;
- `Vector3 == Vector3` - returns whether every component is equal.

## Notes

- `tostring` returns the components separated by `, `.
