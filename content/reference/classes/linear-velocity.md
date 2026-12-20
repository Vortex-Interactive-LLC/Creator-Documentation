---
title: LinearVelocity
description: Pushes the part its attachment is on toward a target velocity.
---

## Summary

A `LinearVelocity` pushes the unanchored part that its `Attachment0` is inside until it moves at `VectorVelocity`. It does nothing until `Attachment0` is set, and while it is not in the `Workspace`. See the [Physics Movers guide](../../guides/physics-movers.md).

```luau
local attachment = Instance.new("Attachment")
attachment.Parent = part

local dash = Instance.new("LinearVelocity")
dash.Attachment0 = attachment
dash.RelativeTo = Enum.ActuatorRelativeTo.World
dash.VectorVelocity = Vector3.new(0, 0, -60)
dash.MaxForce = 1e6
dash.Parent = part
```

## Properties

- `Attachment0` - [`Attachment`](./attachment.md) | `nil`, the attachment whose part is pushed. Defaults to `nil`;
- `Attachment1` - [`Attachment`](./attachment.md) | `nil`, used for the direction when `RelativeTo` is `Attachment1`. Defaults to `nil`;
- `RelativeTo` - [`Enum.ActuatorRelativeTo`](../globals/enum.md): `Attachment0` turns `VectorVelocity` with `Attachment0`, `Attachment1` turns it with `Attachment1` and does nothing while `Attachment1` is `nil`, and `World` uses it as it is. Defaults to `Attachment0`;
- `Enabled` - `boolean`, whether the velocity is applied. Defaults to `true`;
- `VectorVelocity` - [`Vector3`](../datatypes/vector3.md), the velocity to reach in studs per second. Defaults to `0, 0, 0`;
- `MaxForce` - `number`, the most force the mover uses, in total across all axes. Defaults to `1000`;
- `ForceLimitsEnabled` - `boolean`, whether `MaxForce` applies. When `false` the part reaches `VectorVelocity` as fast as it can. Defaults to `true`;
- `Name`, `ClassName`, `Parent`.
