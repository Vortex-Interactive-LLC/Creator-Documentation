---
title: BodyGyro
description: Turns the part it is inside to face an orientation.
---

## Summary

A `BodyGyro` turns the unanchored part it is inside until the part faces `CFrame`, and holds it there. It has no effect on an anchored part. See the [Physics Movers guide](../../guides/physics-movers.md). For new work, prefer [`AlignOrientation`](./align-orientation.md).

```luau
local gyro = Instance.new("BodyGyro")
gyro.CFrame = CFrame.new()
gyro.MaxTorque = Vector3.new(1e6, 1e6, 1e6)
gyro.Parent = part
```

## Properties

- `CFrame` - [`CFrame`](../datatypes/cframe.md), the orientation to hold. Only its rotation is used. Defaults to the identity;
- `MaxTorque` - [`Vector3`](../datatypes/vector3.md), the most torque used around each world axis. Defaults to `4000, 4000, 4000`;
- `P` - `number`, how strongly the part is turned toward `CFrame`. Defaults to `3000`;
- `D` - `number`, how strongly the part's spin is slowed. Defaults to `500`;
- `Name`, `ClassName`, `Parent`.
