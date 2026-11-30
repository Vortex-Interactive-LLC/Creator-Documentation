---
title: BodyAngularVelocity
description: Spins an unanchored part toward a target angular velocity.
---

## Summary

A `BodyAngularVelocity` inside an unanchored [`Part`](./part.md) spins the part's assembly toward `AngularVelocity`. See the [Physics Movers guide](../../guides/physics-movers.md).

## Properties

- `AngularVelocity` - [`Vector3`](../datatypes/vector3.md), the target angular velocity in radians per second. Defaults to `0, 2, 0`;
- `MaxTorque` - [`Vector3`](../datatypes/vector3.md), the most torque applied on each axis. Defaults to `4000, 4000, 4000`;
- `P` - `number`, how strongly it corrects toward the target. Defaults to `1250`;
- `Name`, `ClassName`, `Parent`.
