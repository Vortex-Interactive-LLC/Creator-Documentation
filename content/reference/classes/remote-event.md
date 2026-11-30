---
title: RemoteEvent
description: Sends messages between the server and clients.
---

## Summary

A `RemoteEvent` sends one-way messages from the server to clients and from clients to the server. It is usually kept in [`ReplicatedStorage`](./replicated-storage.md) so both sides can find it. See [Remote events](../../guides/remote-events.md).

```luau
-- Script
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local remote = ReplicatedStorage:WaitForChild("Message")

remote.OnServerEvent:Connect(function(player, text)
	print(player.Name, "sent", text)
	remote:FireAllClients(player.Name .. ": " .. text)
end)
```

```luau
-- LocalScript
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local remote = ReplicatedStorage:WaitForChild("Message")

remote.OnClientEvent:Connect(function(text)
	print(text)
end)

remote:FireServer("Hello")
```

## Methods

- `FireServer(...: any)` - sends the arguments to the server. Client only;
- `FireClient(player: Player, ...: any)` - sends the arguments to one client. Server only;
- `FireAllClients(...: any)` - sends the arguments to every client. Server only.

## Signals

- `OnServerEvent(player: Player, ...: any)` - fires on the server when a client calls `FireServer`, with the sending player first;
- `OnClientEvent(...: any)` - fires on a client when the server calls `FireClient` or `FireAllClients`.

## Notes

- Arguments can be `nil`, booleans, numbers, strings, `Vector3`, `Vector2`, `CFrame`, `Color3`, `UDim`, `UDim2`, `Rect`, `NumberRange`, `EnumItem`, instances, and tables of those. Other values raise an error;
- An instance the receiving side cannot see arrives as `nil`;
- A call can have at most 1024 arguments, tables nested at most 16 deep, and 256 KB of text in total.
