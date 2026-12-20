---
title: RaycastParams
description: Settings that control what a cast can hit.
---
<!-- 
RaycastParams
Revision 1
Written by Kindtracker on September 19, 2026
-->

## Summary

A `RaycastParams` controls what [`Workspace:Raycast`](../classes/workspace.md), `Spherecast`, and `Blockcast` can hit. A table with the same fields is also accepted.

```luau
local params = RaycastParams.new()
params.FilterDescendantsInstances = { workspace.Wall }
params.FilterType = Enum.RaycastFilterType.Exclude

local result = workspace:Raycast(Vector3.new(0, 5, 10), Vector3.new(0, 0, -40), params)
```

## Constructors

- `RaycastParams.new(): RaycastParams` - returns params with the defaults below.

## Properties

- `FilterDescendantsInstances` - `{ Instance }`, the instances the filter applies to, including their descendants. Defaults to `{}`;
- `FilterType` - `Enum.RaycastFilterType`. `Exclude` ignores the listed instances, and `Include` hits only them. The strings `"Exclude"` and `"Include"` are also accepted. Defaults to `Exclude`;
- `IgnoreWater` - `boolean`, whether terrain water is ignored. Defaults to `false`;
- `RespectCanCollide` - `boolean`, whether parts with `CanCollide` set to `false` are ignored, even when `CanQuery` is `true`. Defaults to `false`;
- `CollisionGroup` - `string`. Only parts whose group collides with this group can be hit. A group that is not registered counts as `"Default"`. Characters are always hit. Defaults to `"Default"`.

## Methods

- `AddToFilter(instances: Instance | { Instance })` - adds instances to `FilterDescendantsInstances`.
