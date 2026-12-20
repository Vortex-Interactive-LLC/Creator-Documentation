---
title: Attachment
description: A point on a part that other objects attach to.
---

## Summary

An `Attachment` marks a position and direction on the [`Part`](./part.md) it is inside. Constraints, [`VectorForce`](./vector-force.md), [`Torque`](./torque.md), [`LinearVelocity`](./linear-velocity.md), [`AlignPosition`](./align-position.md), [`AlignOrientation`](./align-orientation.md), [`AngularVelocity`](./angular-velocity.md), [`Beam`](./beam.md), and [`Trail`](./trail.md) connect to attachments. A [`ParticleEmitter`](./particle-emitter.md), [`Fire`](./fire.md), [`Smoke`](./smoke.md), [`Sparkles`](./sparkles.md), [`PointLight`](./point-light.md), [`SpotLight`](./spot-light.md), or [`ProximityPrompt`](./proximity-prompt.md) inside an attachment uses its position.

```luau
local attachment = Instance.new("Attachment")
attachment.CFrame = CFrame.new(0, 2, 0)
attachment.Parent = part
```

## Properties

- `CFrame` - [`CFrame`](../datatypes/cframe.md), the position and rotation of the attachment relative to its parent part. Defaults to the identity `CFrame`;
- `Position` - [`Vector3`](../datatypes/vector3.md), the position part of `CFrame`;
- `Orientation` - [`Vector3`](../datatypes/vector3.md), the rotation part of `CFrame`, in degrees;
- `WorldCFrame` - [`CFrame`](../datatypes/cframe.md), the position and rotation of the attachment in the world;
- `WorldPosition` - [`Vector3`](../datatypes/vector3.md), the position of the attachment in the world;
- `WorldOrientation` - [`Vector3`](../datatypes/vector3.md), the rotation of the attachment in the world, in degrees;
- `Axis` - [`Vector3`](../datatypes/vector3.md), the direction the attachment's X axis points in, relative to its parent part;
- `SecondaryAxis` - [`Vector3`](../datatypes/vector3.md), the direction the attachment's Y axis points in, relative to its parent part;
- `WorldAxis` - [`Vector3`](../datatypes/vector3.md), the same as `Axis`, in the world;
- `WorldSecondaryAxis` - [`Vector3`](../datatypes/vector3.md), the same as `SecondaryAxis`, in the world;
- `Visible` - `boolean`, whether a marker is drawn at the attachment. Defaults to `false`;
- `Name`, `ClassName`, `Parent`.

## Notes

- Every property can be set. Setting a world property changes `CFrame` so the attachment matches it.
