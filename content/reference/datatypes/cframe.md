---
title: CFrame
description: A position and rotation in 3D space.
---

## Summary

A `CFrame` (coordinate frame) holds a position and a rotation. Parts, attachments, and the camera use it for placement. A `CFrame` cannot be changed after it is created; operations return a new one.

```luau
local start = CFrame.new(0, 10, 0)
local turned = start * CFrame.Angles(0, math.rad(90), 0)
local facing = CFrame.lookAt(Vector3.new(0, 5, 0), Vector3.new(10, 5, 10))

workspace.Part.CFrame = turned
print(facing.LookVector)
```

## Constructors

- `CFrame.new(): CFrame` - returns the identity `CFrame`;
- `CFrame.new(position: Vector3): CFrame` - returns a `CFrame` at `position` with no rotation;
- `CFrame.new(position: Vector3, lookAt: Vector3): CFrame` - returns a `CFrame` at `position` facing `lookAt`;
- `CFrame.new(x: number, y: number, z: number): CFrame` - returns a `CFrame` at `x`, `y`, `z` with no rotation;
- `CFrame.new(x, y, z, qX, qY, qZ, qW): CFrame` - returns a `CFrame` with a position and a rotation quaternion;
- `CFrame.new(x, y, z, r00, r01, r02, r10, r11, r12, r20, r21, r22): CFrame` - returns a `CFrame` with a position and a rotation matrix given by rows;
- `CFrame.lookAt(at: Vector3, target: Vector3, up: Vector3?): CFrame` - returns a `CFrame` at `at` whose `LookVector` points at `target`. `up` defaults to `Vector3.yAxis`;
- `CFrame.Angles(rx: number, ry: number, rz: number): CFrame` - returns a rotation from angles in radians around the X, Y, and Z axes. `CFrame.fromEulerAnglesXYZ` is the same;
- `CFrame.fromEulerAnglesYXZ(rx: number, ry: number, rz: number): CFrame` - returns a rotation from angles in radians, applied in Y, X, Z order. `CFrame.fromOrientation` is the same;
- `CFrame.fromAxisAngle(axis: Vector3, angle: number): CFrame` - returns a rotation of `angle` radians around `axis`;
- `CFrame.fromMatrix(position: Vector3, vX: Vector3, vY: Vector3, vZ: Vector3?): CFrame` - returns a `CFrame` from a position and the right, up, and back vectors. `vZ` defaults to the cross product of `vX` and `vY`.

## Constants

- `CFrame.identity` - the `CFrame` at `0, 0, 0` with no rotation.

## Properties

- `Position` - [`Vector3`](./vector3.md), the position. `p` is the same;
- `X`, `Y`, `Z` - `number`, the components of `Position`;
- `Rotation` - `CFrame`, the same rotation at `0, 0, 0`;
- `LookVector` - [`Vector3`](./vector3.md), the forward direction, which is the negative Z axis;
- `RightVector` - [`Vector3`](./vector3.md), the X axis. `XVector` is the same;
- `UpVector` - [`Vector3`](./vector3.md), the Y axis. `YVector` is the same;
- `ZVector` - [`Vector3`](./vector3.md), the Z axis, which points backward.

## Methods

- `Inverse(): CFrame` - returns the inverse, so that `cf * cf:Inverse()` is the identity;
- `Lerp(goal: CFrame, alpha: number): CFrame` - returns the `CFrame` `alpha` of the way to `goal`, blending position and rotation;
- `ToWorldSpace(cf: CFrame): CFrame` - returns `self * cf`;
- `ToObjectSpace(cf: CFrame): CFrame` - returns `self:Inverse() * cf`;
- `PointToWorldSpace(point: Vector3): Vector3` - returns `self * point`;
- `PointToObjectSpace(point: Vector3): Vector3` - returns `self:Inverse() * point`;
- `VectorToWorldSpace(vector: Vector3): Vector3` - rotates `vector` by the rotation, ignoring the position;
- `VectorToObjectSpace(vector: Vector3): Vector3` - rotates `vector` by the inverse rotation, ignoring the position;
- `ToEulerAnglesXYZ(): (number, number, number)` - returns the angles in radians that `CFrame.Angles` takes;
- `ToEulerAnglesYXZ(): (number, number, number)` - returns the angles in radians that `CFrame.fromEulerAnglesYXZ` takes. `ToOrientation` is the same;
- `GetComponents(): ...number` - returns the 12 numbers that `CFrame.new` takes: the position, then the rotation matrix by rows. `components` is the same.

## Operators

- `CFrame * CFrame` - returns the combined `CFrame`, applying the right side in the space of the left;
- `CFrame * Vector3` - returns the point moved into world space, the same as `PointToWorldSpace`;
- `CFrame + Vector3`, `CFrame - Vector3` - returns the `CFrame` moved by the vector, with the same rotation;
- `CFrame == CFrame` - returns whether every component is equal.

## Notes

- Angles are in radians. `math.rad` converts degrees to radians.
