---
title: BodyVelocity
description: Pushes an unanchored part toward a target velocity.
---

## Summary

A `BodyVelocity` inside an unanchored [`Part`](./part.md) pushes the part's assembly toward `Velocity`. See the [Physics Movers guide](../../guides/physics-movers.md).

## Properties

- `Velocity` - [`Vector3`](../datatypes/vector3.md), the target velocity in studs per second. Defaults to `0, 2, 0`;
- `MaxForce` - [`Vector3`](../datatypes/vector3.md), the most force applied on each axis. Defaults to `4000, 4000, 4000`;
- `P` - `number`, how strongly it corrects toward the target. Defaults to `1250`;
- `Name`, `ClassName`, `Parent`.
