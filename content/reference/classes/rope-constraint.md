---
title: RopeConstraint
description: Keeps two attachments from moving further apart than a length.
---

## Summary

A `RopeConstraint` lets its attachments move freely until they are `Length` apart, then stops them. It does nothing until both attachments are set, while it is disabled, while both parts are anchored, or while it is not in the `Workspace`. See the [Constraints guide](../../guides/constraints.md).

### Example

```luau
local rope = Instance.new("RopeConstraint")
rope.Attachment0 = first
rope.Attachment1 = second
rope.Length = 8
rope.Visible = true
rope.Parent = workspace
```

## Properties

- `Attachment0` - [`Attachment`](./attachment.md) | `nil`, the attachment on the first part. Defaults to `nil`;
- `Attachment1` - [`Attachment`](./attachment.md) | `nil`, the attachment on the second part. Defaults to `nil`;
- `Enabled` - `boolean`, defaults to `true`. When `false` the parts are not joined;
- `Length` - `number`, the longest distance between the attachments, from 0. Defaults to `5`;
- `Thickness` - `number`, the width of the drawn rope, from 0. Defaults to `0.1`;
- `Visible` - `boolean`, defaults to `false`. When `true` the constraint is drawn in the game;
- `Color` - [`Color3`](../datatypes/color3.md), the drawing color. Defaults to a warm yellow;
- `Name`, `ClassName`, `Parent`.
