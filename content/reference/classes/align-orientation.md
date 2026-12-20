---
title: AlignOrientation
description: Turns the part its attachment is on to face an orientation.
---

## Summary

An `AlignOrientation` turns the unanchored part that its `Attachment0` is inside until `Attachment0` faces the target orientation. The target is either the orientation of `Attachment1` or a fixed `CFrame`. It does nothing until `Attachment0` is set, and while it is not in the `Workspace`. See the [Physics Movers guide](../../guides/physics-movers.md).

```luau
local attachment = Instance.new("Attachment")
attachment.Parent = part

local upright = Instance.new("AlignOrientation")
upright.Attachment0 = attachment
upright.Mode = Enum.AlignMode.OneAttachment
upright.CFrame = CFrame.new()
upright.Parent = part
```

## Properties

- `Attachment0` - [`Attachment`](./attachment.md) | `nil`, the attachment that is turned to the target. Defaults to `nil`;
- `Attachment1` - [`Attachment`](./attachment.md) | `nil`, the target when `Mode` is `TwoAttachment`. Does nothing while it is `nil`. When its part is unanchored and simulated, it is turned with an equal and opposite torque. Defaults to `nil`;
- `Mode` - [`Enum.AlignMode`](../globals/enum.md): `OneAttachment` aims at the orientation of `CFrame`, `TwoAttachment` aims at `Attachment1`. Defaults to `TwoAttachment`;
- `CFrame` - [`CFrame`](../datatypes/cframe.md), the orientation to aim at when `Mode` is `OneAttachment`. Only its rotation is used. Defaults to the identity;
- `Enabled` - `boolean`, whether the part is turned. Defaults to `true`;
- `Responsiveness` - `number`, how quickly the part closes the angle. Higher values reach the target sooner. Defaults to `10`;
- `MaxAngularVelocity` - `number`, the fastest the part turns toward the target, in radians per second. Defaults to `1e9`;
- `MaxTorque` - `number`, the most torque used, in total across all axes. Defaults to `10000`;
- `TorqueLimitsEnabled` - `boolean`, whether `MaxTorque` applies. Defaults to `true`;
- `RigidityEnabled` - `boolean`, when `true` the part tries to reach the target within one physics step, ignoring `Responsiveness` and `MaxAngularVelocity`. `MaxTorque` still limits it. Defaults to `false`;
- `Name`, `ClassName`, `Parent`.
