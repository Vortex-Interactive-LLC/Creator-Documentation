---
title: HingeConstraint
description: Lets two parts turn around one axis, with optional limits, motor, and servo.
---

## Summary

A `HingeConstraint` joins two parts so that they turn around the X axis of their attachments. It does nothing until both attachments are set, while it is disabled, while both parts are anchored, or while it is not in the `Workspace`. See the [Constraints guide](../../guides/constraints.md).

### Example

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
- `Enabled` - `boolean`, defaults to `true`. When `false` the parts are not joined;
- `LimitsEnabled` - `boolean`, defaults to `false`. When `true` the angle stays between `LowerAngle` and `UpperAngle`;
- `LowerAngle` - `number`, in degrees from -180 to 180. Defaults to `-45`;
- `UpperAngle` - `number`, in degrees from -180 to 180. Defaults to `45`;
- `ActuatorType` - `Enum.ActuatorType`: `None` lets the hinge turn freely, `Motor` turns it at `AngularSpeed`, and `Servo` turns it to `TargetAngle`. Defaults to `None`;
- `AngularSpeed` - `number`, the target speed of a motor in radians per second. Defaults to `0`;
- `MotorMaxTorque` - `number`, the most torque a motor uses, from 0. Defaults to `10000`;
- `TargetAngle` - `number`, the angle a servo holds, in degrees from -180 to 180. Defaults to `0`;
- `ServoMaxTorque` - `number`, the most torque a servo uses, from 0. Defaults to `10000`;
- `Visible` - `boolean`, defaults to `false`. When `true` the constraint is drawn in the game;
- `Color` - [`Color3`](../datatypes/color3.md), the drawing color. Defaults to a warm yellow;
- `Name`, `ClassName`, `Parent`.
