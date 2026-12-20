---
title: Physics Movers
description: Push, steer, and hold unanchored parts with velocity, align, and force movers, and kick them with impulses.
---
Physics movers push or spin an unanchored part through the physics simulation. They act every physics step while they are in place.

```luau
local part = Instance.new("Part")
part.Anchored = false
part.Parent = workspace

local mover = Instance.new("BodyVelocity")
mover.Velocity = Vector3.new(10, 0, 0)
mover.MaxForce = Vector3.new(1e6, 1e6, 1e6)
mover.Parent = part
```

There are two families. The older `Body` movers (`BodyVelocity`, `BodyPosition`, `BodyGyro`, `BodyAngularVelocity`) act on the unanchored part they are inside. The attachment-based movers (`LinearVelocity`, `AngularVelocity`, `AlignPosition`, `AlignOrientation`, `VectorForce` and `Torque`) act on the part that their `Attachment0` is inside, and do nothing until `Attachment0` is set. Neither family moves an anchored part.

## Choosing a mover

| You want to | Use |
| --- | --- |
| Move a part at a steady velocity, such as a conveyor or a dash | `LinearVelocity` |
| Spin a part at a steady rate | `AngularVelocity` |
| Make a part follow another part or a point, such as a pet or a held item | `AlignPosition` |
| Keep a part facing a direction or matching another part, such as keeping it upright | `AlignOrientation` |
| Push with a constant force, such as thrust or wind | `VectorForce` |
| Twist with a constant torque | `Torque` |
| Give a part a single kick | `ApplyImpulse`, `ApplyAngularImpulse` or `ApplyImpulseAtPosition` |
| Keep an older script working | The matching `Body` mover |

Prefer the attachment-based movers for new work. They can be placed at an attachment, limit force with a single value, and the align movers can follow a moving attachment on another part. The `Body` movers take per-axis limits and `P` and `D` gains, which older scripts rely on.

## The movers

| Class | What it does | Properties (default) |
| --- | --- | --- |
| [`BodyVelocity`](../reference/classes/body-velocity.md) | Pushes the part toward a target velocity. | `Velocity` (`0, 2, 0`), `MaxForce` (`4000, 4000, 4000`), `P` (`1250`) |
| [`BodyPosition`](../reference/classes/body-position.md) | Pulls the part toward a world position and damps its motion. | `Position` (`0, 0, 0`), `MaxForce` (`4000, 4000, 4000`), `P` (`10000`), `D` (`1250`) |
| [`BodyGyro`](../reference/classes/body-gyro.md) | Turns the part to face an orientation and holds it there. | `CFrame`, `MaxTorque` (`4000, 4000, 4000`), `P` (`3000`), `D` (`500`) |
| [`BodyAngularVelocity`](../reference/classes/body-angular-velocity.md) | Spins the part toward a target angular velocity. | `AngularVelocity` (`0, 2, 0`), `MaxTorque` (`4000, 4000, 4000`), `P` (`1250`) |
| [`LinearVelocity`](../reference/classes/linear-velocity.md) | Pushes the part toward a target velocity at an [`Attachment`](../reference/classes/attachment.md). | `VectorVelocity` (`0, 0, 0`), `MaxForce` (`1000`), `ForceLimitsEnabled`, `Attachment0`, `Attachment1`, `RelativeTo`, `Enabled` |
| [`AngularVelocity`](../reference/classes/angular-velocity.md) | Spins the part toward a target angular velocity at an [`Attachment`](../reference/classes/attachment.md). | `AngularVelocity` (`0, 0, 0`), `MaxTorque` (`1000`), `TorqueLimitsEnabled`, `Attachment0`, `Attachment1`, `RelativeTo`, `Enabled` |
| [`AlignPosition`](../reference/classes/align-position.md) | Pulls the part to the position of another attachment, or to a fixed position. | `Mode` (`TwoAttachment`), `Position`, `Responsiveness` (`10`), `MaxVelocity`, `MaxForce` (`10000`), `ForceLimitsEnabled`, `ApplyAtCenterOfMass`, `RigidityEnabled`, `Attachment0`, `Attachment1`, `Enabled` |
| [`AlignOrientation`](../reference/classes/align-orientation.md) | Turns the part to the orientation of another attachment, or to a fixed orientation. | `Mode` (`TwoAttachment`), `CFrame`, `Responsiveness` (`10`), `MaxAngularVelocity`, `MaxTorque` (`10000`), `TorqueLimitsEnabled`, `RigidityEnabled`, `Attachment0`, `Attachment1`, `Enabled` |
| [`VectorForce`](../reference/classes/vector-force.md) | Applies a constant force at an [`Attachment`](../reference/classes/attachment.md). | `Force` (`1000, 0, 0`), `Attachment0`, `Attachment1`, `RelativeTo`, `ApplyAtCenterOfMass`, `Enabled` |
| [`Torque`](../reference/classes/torque.md) | Applies a constant torque on the part of an [`Attachment`](../reference/classes/attachment.md). | `Torque` (`0, 0, 0`), `Attachment0`, `Attachment1`, `RelativeTo`, `Enabled` |

`P` controls how strongly the mover corrects toward its target, and `D` how strongly `BodyPosition` resists motion. `MaxForce` and `MaxTorque` limit the effort per axis.

```luau
local attachment = Instance.new("Attachment")
attachment.Parent = part

local lift = Instance.new("VectorForce")
lift.Attachment0 = attachment
lift.RelativeTo = Enum.ActuatorRelativeTo.World
lift.Force = Vector3.new(0, 5000, 0)
lift.Parent = part
```

Several movers on one part add together. Removing a mover, or setting its parent to `nil`, stops its effect.

## Holding a part in the air

```luau
local hold = Instance.new("BodyPosition")
hold.Position = Vector3.new(0, 30, 0)
hold.MaxForce = Vector3.new(1e6, 1e6, 1e6)
hold.Parent = part
```

> [!NOTE]
> Moving a part with movers is different from moving it by setting `Position` or by tweening it. Movers go through the physics simulation, so the part collides with other parts along the way. See [Tweening](./tweening.md) for scripted motion.

## Knockback and dashes

To give a part a one-time kick, use an impulse instead of a mover. `ApplyImpulse` changes the velocity of the part's whole assembly by the impulse divided by its mass, so multiply by `AssemblyMass` to get the same speed change on any part:

```luau
local root = character.HumanoidRootPart
root:ApplyImpulse(Vector3.new(0, 50, -80) * root.AssemblyMass)
```

`ApplyAngularImpulse` spins the assembly the same way, and `ApplyImpulseAtPosition` kicks it at a world position so it also rotates. Anchored parts ignore impulses.

## Limits

- `LinearVelocity` and `AngularVelocity` always target a full vector. There are no line or plane modes.
- `AlignPosition` and `AlignOrientation` in `TwoAttachment` mode also push back on the part that holds `Attachment1`, if it is unanchored.
- Setting `RigidityEnabled` on an align mover makes it try to reach its target within one physics step. `Responsiveness` and the max velocity are ignored, and the force or torque limit still applies.
- Impulses do nothing to anchored parts.
