---
title: Folder
description: A container that groups instances.
---

## Summary

A `Folder` holds other instances to organize them. It has no behavior of its own and is not drawn. Unlike a [`Model`](./model.md), it has no pivot and cannot be moved as a group.

```luau
local folder = Instance.new("Folder")
folder.Name = "Coins"
folder.Parent = workspace
```

## Properties

- `Name`, `ClassName`, `Parent`.
