---
title: ServerStorage
description: Holds instances that only the server can see.
---

## Summary

`ServerStorage` holds instances that only the server can see. Nothing inside it is sent to clients, and instances in it are not drawn or simulated. Scripts do not run inside it.

```luau
local ServerStorage = game:GetService("ServerStorage")

local template = ServerStorage:WaitForChild("Enemy")
local enemy = template:Clone()
enemy.Parent = workspace
```

## Properties

- `Name`, `ClassName`, `Parent`.
