---
title: Ray
description: A line with a start point and a direction.
---

## Summary

A `Ray` has an `Origin` and a `Direction`. [`Mouse.UnitRay`](../classes/mouse.md) and [`Camera:ViewportPointToRay`](../classes/camera.md) return one.

```luau
local ray = workspace.CurrentCamera:ViewportPointToRay(mouse.X, mouse.Y)
local result = workspace:Raycast(ray.Origin, ray.Direction * 500)
```

## Constructors

- `Ray.new(origin: Vector3, direction: Vector3): Ray` - returns a ray.

## Properties

- `Origin` - [`Vector3`](./vector3.md), the start point;
- `Direction` - [`Vector3`](./vector3.md), the direction and length;
- `Unit` - `Ray`, the same ray with a `Direction` of length `1`.

## Methods

- `ClosestPoint(point: Vector3): Vector3` - returns the point on the ray closest to `point`. Points behind `Origin` return `Origin`;
- `Distance(point: Vector3): number` - returns the distance from `point` to `ClosestPoint(point)`.

## Notes

- `ClosestPoint` and `Distance` expect a `Direction` of length `1`. Use `Unit` first for other rays.
