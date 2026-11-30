---
title: HingeConstraint
description: Lets two parts turn around one axis, with optional limits, motor, and servo.
---

## Summary

A `HingeConstraint` joins two parts so that they turn around the X axis of their attachments. It does nothing until both attachments are set, while it is disabled, while both parts are anchored, or while it is not in the `Workspace`. See the [Constraints guide](../../guides/constraints.md).

```luau
local hinge = Instance.new("HingeConstraint")
hinge.Attachment0 = first
hinge.Attachment1 = second
hinge.ActuatorType = Enum.ActuatorType.Motor
hinge.AngularSpeed = 2
hinge.Parent = workspace
```

## Properties

- `Attachment0` - [`Attachment`](./attachment.md) | `nil`, the attachment on the first part. Defaults to `nil`;
- `Attachment1` - [`Attachment`](./attachment.md) | `nil`, the attachment on the second part. Defaults to `nil`;
- `Enabled` - `boolean`, whether the parts are joined. Defaults to `true`;
- `LimitsEnabled` - `boolean`, whether the angle stays between `LowerAngle` and `UpperAngle`. Defaults to `false`;
- `LowerAngle` - `number` from `-180` to `180`, the lowest angle in degrees. Defaults to `-45`;
- `UpperAngle` - `number` from `-180` to `180`, the highest angle in degrees. Defaults to `45`;
- `ActuatorType` - [`Enum.ActuatorType`](../globals/enum.md): `None` lets the hinge turn freely, `Motor` turns it at `AngularSpeed`, and `Servo` turns it to `TargetAngle`. Defaults to `None`;
- `AngularSpeed` - `number`, the target speed of a motor in radians per second. Defaults to `0`;
- `MotorMaxTorque` - `number` from `0`, the most torque a motor uses. Defaults to `10000`;
- `TargetAngle` - `number` from `-180` to `180`, the angle in degrees a servo holds. Defaults to `0`;
- `ServoMaxTorque` - `number` from `0`, the most torque a servo uses. Defaults to `10000`;
- `Visible` - `boolean`, whether the constraint is drawn in the game. Defaults to `false`;
- `Color` - [`Color3`](../datatypes/color3.md), the color it is drawn in. Defaults to `245, 204, 48` in RGB;
- `Name`, `ClassName`, `Parent`.
