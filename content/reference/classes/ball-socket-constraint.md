---
title: BallSocketConstraint
description: Lets two parts turn freely around a point, with optional swing and twist limits.
---

## Summary

A `BallSocketConstraint` keeps its two attachments together while the parts turn around the point. It does nothing until both attachments are set, while it is disabled, while both parts are anchored, or while it is not in the `Workspace`. See the [Constraints guide](../../guides/constraints.md).

```luau
local socket = Instance.new("BallSocketConstraint")
socket.Attachment0 = first
socket.Attachment1 = second
socket.LimitsEnabled = true
socket.UpperAngle = 50
socket.Parent = workspace
```

## Properties

- `Attachment0` - [`Attachment`](./attachment.md) | `nil`, the attachment on the first part. Defaults to `nil`;
- `Attachment1` - [`Attachment`](./attachment.md) | `nil`, the attachment on the second part. Defaults to `nil`;
- `Enabled` - `boolean`, whether the parts are joined. Defaults to `true`;
- `LimitsEnabled` - `boolean`, whether the second part cannot swing further than `UpperAngle` from the X axis of the attachments. Defaults to `false`;
- `UpperAngle` - `number` from `0` to `180`, the widest swing in degrees. Defaults to `45`;
- `TwistLimitsEnabled` - `boolean`, whether the twist around the X axis stays between `TwistLowerAngle` and `TwistUpperAngle`. Defaults to `false`;
- `TwistLowerAngle` - `number` from `-180` to `180`, the lowest twist in degrees. Defaults to `-45`;
- `TwistUpperAngle` - `number` from `-180` to `180`, the highest twist in degrees. Defaults to `45`;
- `Visible` - `boolean`, whether the constraint is drawn in the game. Defaults to `false`;
- `Color` - [`Color3`](../datatypes/color3.md), the color it is drawn in. Defaults to `245, 204, 48` in RGB;
- `Name`, `ClassName`, `Parent`.
