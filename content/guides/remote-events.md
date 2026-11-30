---
title: Remote Events
description: One way communication between the server and clients.
---
## Summary

RemoteEvents send one-way messages between the server and clients for events like input, state changes, or game actions. Use `FireServer` from the client and `OnServerEvent` on the server, or use `FireClient`/`FireAllClients` from the server and handle `OnClientEvent` on the client.

A [`RemoteEvent`](../reference/classes/remote-event.md) enables one-way communication between the server and clients. It does not wait for a response and returns nothing. For a call that needs a response, use [RemoteFunction](./remote-functions.md) instead.

Remote events are usually kept in [`ReplicatedStorage`](../reference/classes/replicated-storage.md), which both the server and clients can see.
> [!WARNING]
> A modified client can call `FireServer` with any arguments. The server checks every argument before acting on it.

## Example
In this example, pressing `E` changes a part named `ColorBlock` to a random color. Key presses are detected on the client, and the color change happens on the server so every player sees it.

## Server Script
- placed in [`ServerScriptService`](../reference/classes/server-script-service.md)
- with a `RemoteEvent` named `ChangeColor` in `ReplicatedStorage`
```luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local changeColor = ReplicatedStorage.ChangeColor
local colorBlock = workspace.ColorBlock

changeColor.OnServerEvent:Connect(function(player)
    colorBlock.Color = Color3.fromRGB(math.random(0, 255), math.random(0, 255), math.random(0, 255))
end)
```

## Client Script
- placed in `StarterPlayerScripts`
```luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")

local changeColor = ReplicatedStorage.ChangeColor

UserInputService.InputBegan:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.E then
        changeColor:FireServer()
    end
end)
```

## Notes

- `OnServerEvent` receives the `Player` who fired the event first;
- Arguments can be `nil`, booleans, numbers, strings, most datatypes, instances, and tables of those. An instance the receiving side cannot see arrives as `nil`;
- See the [`RemoteEvent`](../reference/classes/remote-event.md) reference for every method, signal, and limit.
