---
title: Constraints
description: Join parts with hinges, ball sockets, ropes, and springs.
---
A constraint joins two parts through an [`Attachment`](../reference/classes/attachment.md) on each. Unlike a [`WeldConstraint`](../reference/classes/weld-constraint.md), which fixes parts in place, a constraint lets them move relative to each other in a controlled way. Put the constraint anywhere inside the `Workspace`, set `Attachment0` and `Attachment1`, and make sure at least one of the two parts is unanchored.

```luau
local post = workspace.DoorPost
local door = workspace.Door

local first = Instance.new("Attachment")
first.Orientation = Vector3.new(0, 0, 90)
first.Parent = post

local second = Instance.new("Attachment")
second.Position = Vector3.new(-3.5, 0, 0)
second.Orientation = Vector3.new(0, 0, 90)
second.Parent = door

local hinge = Instance.new("HingeConstraint")
hinge.Attachment0 = first
hinge.Attachment1 = second
hinge.LimitsEnabled = true
hinge.LowerAngle = -100
hinge.UpperAngle = 100
hinge.Parent = post
```

The two attachments mark where the parts are joined, so they should be at the same place in the world when you create the constraint. A constraint does nothing while an attachment is missing, while it is disabled, while it is not in the `Workspace`, or while both parts are anchored.

## The constraints

| Class | What it does | Properties (default) |
| --- | --- | --- |
| [`HingeConstraint`](../reference/classes/hinge-constraint.md) | Lets the parts turn around one axis, like a door. | `LimitsEnabled` (`false`), `LowerAngle` (`-45`), `UpperAngle` (`45`), `ActuatorType` (`None`), `AngularSpeed` (`0`), `MotorMaxTorque` (`10000`), `TargetAngle` (`0`), `ServoMaxTorque` (`10000`) |
| [`BallSocketConstraint`](../reference/classes/ball-socket-constraint.md) | Lets the parts turn freely around a point, like a tire swing. | `LimitsEnabled` (`false`), `UpperAngle` (`45`), `TwistLimitsEnabled` (`false`), `TwistLowerAngle` (`-45`), `TwistUpperAngle` (`45`) |
| [`RopeConstraint`](../reference/classes/rope-constraint.md) | Keeps the attachments from moving further apart than `Length`. | `Length` (`5`), `Thickness` (`0.1`) |
| [`SpringConstraint`](../reference/classes/spring-constraint.md) | Pushes and pulls the attachments toward `FreeLength` apart. | `FreeLength` (`5`), `Stiffness` (`100`), `Damping` (`1`), `Thickness` (`0.1`), `Coils` (`3`), `Radius` (`0.4`) |

Every constraint also has `Attachment0`, `Attachment1`, `Enabled`, `Visible` (`false`), and `Color`. Angles are in degrees.

## Hinges

A hinge turns around the X axis of its attachments. Rotate the attachments, not the parts, to choose the direction: an orientation of `0, 0, 90` makes the hinge turn around the vertical axis, and `0, 90, 0` around the Z axis. An angle of `0` is where the two attachments point the same way. With `LimitsEnabled` the angle stays between `LowerAngle` and `UpperAngle`.

Parts joined by a constraint still collide with each other. Leave a small gap where they meet, or they may push each other away.

### Motors and servos

Set `ActuatorType` to turn a hinge into a motor or a servo:

| `ActuatorType` | Behavior |
| --- | --- |
| `None` | The hinge turns freely. |
| `Motor` | Turns at `AngularSpeed` radians per second, using at most `MotorMaxTorque`. |
| `Servo` | Turns to `TargetAngle` and holds it, using at most `ServoMaxTorque`. |

```luau
hinge.ActuatorType = Enum.ActuatorType.Servo
hinge.TargetAngle = 90
```

Changing the speed or the target while the game runs does not rebuild the hinge, so you can animate a servo every frame.

Motors and servos work best on an axis that gravity does not turn the part around, such as a door or a turntable. On a horizontal axis with a heavy part far from the pivot, the part sags under its own weight.

## Ropes and springs

A rope lets the parts move freely until the attachments are `Length` apart, then stops them. A rope does not stretch, and a rope shorter than the distance between the attachments pulls them together. A spring pushes and pulls the attachments toward `FreeLength` apart with a force that grows with `Stiffness`. A higher `Damping` makes it settle faster. A spring with a `Stiffness` of `0` does nothing.

## Ball sockets

A ball socket keeps the attachments together while the parts turn freely. `UpperAngle` limits how far the second part can swing away from the X axis of the attachments, up to 180 degrees. The twist limits restrict turning around that axis.

## Showing a constraint

Set `Visible` to `true` to draw a constraint in the game, using `Color`. A rope is drawn as a straight tube of `Thickness`, a spring as a coil with `Coils` turns of `Radius`, and a hinge or ball socket as a line along its axis. In Vortex Studio, selecting a constraint always draws guides for its attachments and limits, whether or not `Visible` is set.

> [!NOTE]
> A constraint moves parts through physics. Setting a part's `CFrame` or tweening it while it is joined to another part makes the constraint pull it back.

Constraints are built where the part is simulated, so scripts on the server and on the player who owns the part see the same result.
