---
title: ReplicatedStorage
description: A service for instances that both the server and clients can see.
---

## Summary

`ReplicatedStorage` holds instances that are sent to every client but are not part of the world. Instances in it are not drawn or simulated. It is used for [`RemoteEvent`](./remote-event.md) and [`RemoteFunction`](./remote-function.md) objects, shared [`ModuleScript`](./modulescript.md) code, and models that scripts clone into the `Workspace`.

```luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local remote = Instance.new("RemoteEvent")
remote.Name = "Ping"
remote.Parent = ReplicatedStorage
```

## Notes

- Changes the server makes inside `ReplicatedStorage` replicate to clients. Changes a client makes stay on that client;
- Scripts do not run inside `ReplicatedStorage`;
- It has the properties and methods of an [`Instance`](./instance.md).
