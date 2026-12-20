---
title: AlignPosition
description: Pulls the part its attachment is on to a position.
---

## Summary

An `AlignPosition` moves the unanchored part that its `Attachment0` is inside until `Attachment0` sits at the target position. The target is either the position of `Attachment1` or a fixed `Position`. It does nothing until `Attachment0` is set, and while it is not in the `Workspace`. See the [Physics Movers guide](../../guides/physics-movers.md).

```luau
local pet = workspace.Pet
local petAttachment = Instance.new("Attachment")
petAttachment.Parent = pet

local follow = Instance.new("AlignPosition")
follow.Attachment0 = petAttachment
follow.Attachment1 = player.Character.HumanoidRootPart.RootAttachment
follow.Responsiveness = 15
follow.Parent = pet
```

## Properties

- `Attachment0` - [`Attachment`](./attachment.md) | `nil`, the attachment that is moved to the target. Defaults to `nil`;
- `Attachment1` - [`Attachment`](./attachment.md) | `nil`, the target when `Mode` is `TwoAttachment`. Does nothing while it is `nil`. When its part is unanchored and simulated, it is pushed with an equal and opposite force. Defaults to `nil`;
- `Mode` - [`Enum.AlignMode`](../globals/enum.md): `OneAttachment` aims at `Position`, `TwoAttachment` aims at `Attachment1`. Defaults to `TwoAttachment`;
- `Position` - [`Vector3`](../datatypes/vector3.md), the world position to aim at when `Mode` is `OneAttachment`. Defaults to `0, 0, 0`;
- `Enabled` - `boolean`, whether the part is pulled. Defaults to `true`;
- `Responsiveness` - `number`, how quickly the part closes the gap. Higher values reach the target sooner. Defaults to `10`;
- `MaxVelocity` - `number`, the fastest the part approaches the target, in studs per second. Defaults to `1e9`;
- `MaxForce` - `number`, the most force used, in total across all axes. Defaults to `10000`;
- `ForceLimitsEnabled` - `boolean`, whether `MaxForce` applies. Defaults to `true`;
- `ApplyAtCenterOfMass` - `boolean`, when `true` the force pushes at the part's center of mass and never turns it. When `false` it pushes at `Attachment0`, which can also turn the part. Defaults to `false`;
- `RigidityEnabled` - `boolean`, when `true` the part tries to reach the target within one physics step, ignoring `Responsiveness` and `MaxVelocity`. `MaxForce` still limits it. Defaults to `false`;
- `Name`, `ClassName`, `Parent`.
