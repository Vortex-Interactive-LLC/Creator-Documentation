---
title: StarterPack
description: A service whose tools are copied into every player's backpack.
---

## Summary

Every archivable child of `StarterPack`, such as a [`Tool`](./tool.md), is copied into each player's [`Backpack`](./backpack.md) when they join and each time they respawn. See the [Tools & the Backpack guide](../../guides/tools-and-backpack.md).

```luau
local tool = Instance.new("Tool")
tool.Name = "Torch"
tool.Parent = game:GetService("StarterPack")
```
