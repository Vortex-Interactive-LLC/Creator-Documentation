---
title: SpringConstraint
description: Pushes and pulls two attachments toward a rest length.
---

## Summary

A `SpringConstraint` pushes and pulls its attachments toward `FreeLength` apart. It does nothing until both attachments are set, while it is disabled, while `Stiffness` is `0`, while both parts are anchored, or while it is not in the `Workspace`. See the [Constraints guide](../../guides/constraints.md).

### Example

```luau
local spring = Instance.new("SpringConstraint")
spring.Attachment0 = first
spring.Attachment1 = second
spring.FreeLength = 8
spring.Stiffness = 400
spring.Visible = true
spring.Parent = workspace
```

## Properties

- `Attachment0` - [`Attachment`](./attachment.md) | `nil`, the attachment on the first part. Defaults to `nil`;
- `Attachment1` - [`Attachment`](./attachment.md) | `nil`, the attachment on the second part. Defaults to `nil`;
- `Enabled` - `boolean`, defaults to `true`. When `false` the parts are not joined;
- `FreeLength` - `number`, the distance at which the spring is at rest, from 0. Defaults to `5`;
- `Stiffness` - `number`, how hard the spring pulls, from 0. Defaults to `100`;
- `Damping` - `number`, how quickly the motion dies out, from 0. Defaults to `1`;
- `Thickness` - `number`, the width of the drawn coil's wire, from 0. Defaults to `0.1`;
- `Coils` - `number`, the number of turns in the drawn coil, from 0. Defaults to `3`;
- `Radius` - `number`, the radius of the drawn coil, from 0. Defaults to `0.4`;
- `Visible` - `boolean`, defaults to `false`. When `true` the constraint is drawn in the game;
- `Color` - [`Color3`](../datatypes/color3.md), the drawing color. Defaults to a warm yellow;
- `Name`, `ClassName`, `Parent`.
