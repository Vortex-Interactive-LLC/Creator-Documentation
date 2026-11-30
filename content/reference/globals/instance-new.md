---
title: Instance.new
description: Creates a new Instance of the given class
---

<!-- 
Instance.new
Revision 1

Written by Arbuzyonak on August 30th, 2026
-->

## Summary

`Instance.new(className: string, parent: Instance?): Instance` creates an instance of `className`. When `parent` is given, the new instance is parented to it.

```luau
local part = Instance.new("Part")
part.Name = "Platform"
part.Size = Vector3.new(8, 1, 8)
part.Position = Vector3.new(0, 10, 0)
part.Parent = workspace
```

## Notes

- Setting `Parent` last means scripts listening for new instances see the finished instance;
- Only creatable classes work. Services such as `Workspace`, and classes such as `Player`, raise an error;
- `WedgePart` and `CornerWedgePart` create a [`Part`](../classes/part.md) with `Shape` set to `Wedge` or `CornerWedge`;
- A new [`Part`](../classes/part.md) is anchored and has a `Size` of `4, 1, 2`. See each class page for its defaults.
