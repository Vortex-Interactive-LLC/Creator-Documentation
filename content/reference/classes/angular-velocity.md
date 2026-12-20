---
title: AngularVelocity
description: Spins the part its attachment is on toward a target angular velocity.
---

## Summary

An `AngularVelocity` spins the unanchored part that its `Attachment0` is inside until it turns at `AngularVelocity`. It does nothing until `Attachment0` is set, and while it is not in the `Workspace`. See the [Physics Movers guide](../../guides/physics-movers.md).

```luau
local attachment = Instance.new("Attachment")
attachment.Parent = part

local spin = Instance.new("AngularVelocity")
spin.Attachment0 = attachment
spin.RelativeTo = Enum.ActuatorRelativeTo.World
spin.AngularVelocity = Vector3.new(0, 6, 0)
spin.MaxTorque = 1e6
spin.Parent = part
```

## Properties

- `Attachment0` - [`Attachment`](./attachment.md) | `nil`, the attachment whose part is spun. Defaults to `nil`;
- `Attachment1` - [`Attachment`](./attachment.md) | `nil`, used for the direction when `RelativeTo` is `Attachment1`. Defaults to `nil`;
- `RelativeTo` - [`Enum.ActuatorRelativeTo`](../globals/enum.md): `Attachment0` turns `AngularVelocity` with `Attachment0`, `Attachment1` turns it with `Attachment1` and does nothing while `Attachment1` is `nil`, and `World` uses it as it is. Defaults to `Attachment0`;
- `Enabled` - `boolean`, whether the spin is applied. Defaults to `true`;
- `AngularVelocity` - [`Vector3`](../datatypes/vector3.md), the spin to reach in radians per second around each axis. Defaults to `0, 0, 0`;
- `MaxTorque` - `number`, the most torque the mover uses, in total across all axes. Defaults to `1000`;
- `TorqueLimitsEnabled` - `boolean`, whether `MaxTorque` applies. When `false` the part reaches `AngularVelocity` as fast as it can. Defaults to `true`;
- `Name`, `ClassName`, `Parent`.
