---
title: Your First Script
description: Learn how to make your first script in Vortex Studio.
---

<!-- 
Your first script
Revision 2

Written by Kindtracker on August 29th, 2026
-->

This guide makes a script that prints a message and creates a part. In Vortex Studio, add a `Script` to `ServerScriptService`. A new script contains:
```luau
print("Hello, world!")
```
Playtest the game, and `Hello, world!` appears in the output. Next, create a part:

```luau
local part = Instance.new("Part")
```
A part is drawn only in the `Workspace`, so set its parent:
```luau
part.Parent = workspace
```
Then set its name, size, position, and color:
```luau
part.Name = "MyPart"
part.Size = Vector3.new(2, 2, 2)
part.Position = Vector3.new(0, 10, 0)
part.Color = Color3.fromRGB(192, 32, 12)
part.Anchored = false
```
Playtest again to see a red part named `MyPart` of size `2, 2, 2`, which falls because `Anchored` is `false`.

The [`workspace`](../reference/classes/workspace.md) global is the `Workspace` service. Other services are found with `game:GetService("ServiceName")`.

