---
title: Vector3int16
description: Three whole numbers, used for terrain cells.
---

## Summary

A `Vector3int16` is a position made of three whole numbers. It names a terrain cell in [`Terrain:PasteRegion`](../classes/terrain.md).

## Constructors

- `Vector3int16.new(x: number?, y: number?, z: number?): Vector3int16` - returns a value. Missing components are `0`.

## Properties

- `X`, `Y`, `Z` - `number`, the whole numbers.


## Operators

- `Vector3int16 + Vector3int16`, `Vector3int16 - Vector3int16` - add or subtract each component;
- `-Vector3int16` - negates every component;
- `Vector3int16 == Vector3int16` - returns whether every component is equal.
