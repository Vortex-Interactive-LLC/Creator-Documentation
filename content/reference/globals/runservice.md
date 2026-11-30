---
title: RunService
description: The service that reports where code runs and fires every frame.
---

## Summary

`RunService` tells a script whether it runs on the server or a client, and has signals that fire every frame.

```luau
local RunService = game:GetService("RunService")

RunService.Heartbeat:Connect(function(deltaTime)
	part.CFrame *= CFrame.Angles(0, deltaTime, 0)
end)
```

## Methods

- `IsServer(): boolean` - returns whether the code runs on the server;
- `IsClient(): boolean` - returns whether the code runs on a client;
- `IsStudio(): boolean` - returns whether the code runs in Vortex Studio.

## Signals

- `Stepped(time: number, deltaTime: number)` - fires every frame before physics, with the elapsed game time and the seconds since the last frame;
- `Heartbeat(deltaTime: number)` - fires every frame after physics, with the seconds since the last frame;
- `RenderStepped(deltaTime: number)` - fires every frame before the frame is drawn. Connecting to it raises an error outside a `LocalScript`.

## Notes

- `deltaTime` changes from frame to frame.
