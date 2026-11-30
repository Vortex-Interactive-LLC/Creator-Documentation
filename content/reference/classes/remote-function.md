---
title: RemoteFunction
description: Calls a function on the other side of the network and returns its result.
---

## Summary

A `RemoteFunction` lets a client call a function on the server, or the server call a function on one client, and get its return values. It is usually kept in [`ReplicatedStorage`](./replicated-storage.md). See [Remote functions](../../guides/remote-functions.md).

```luau
-- Script
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local getCoins = ReplicatedStorage:WaitForChild("GetCoins")

getCoins.OnServerInvoke = function(player)
	return player:GetAttribute("Coins") or 0
end
```

```luau
-- LocalScript
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local getCoins = ReplicatedStorage:WaitForChild("GetCoins")

print(getCoins:InvokeServer())
```

## Methods

- `InvokeServer(...: any): ...any` - calls `OnServerInvoke` on the server and yields until it returns. Client only;
- `InvokeClient(player: Player, ...: any): ...any` - calls `OnClientInvoke` on `player`'s client and yields until it returns. Server only.

## Callbacks

- `OnServerInvoke(player: Player, ...: any): ...any` - the function `InvokeServer` calls, with the calling player first. Server only;
- `OnClientInvoke(...: any): ...any` - the function `InvokeClient` calls. Client only.

## Notes

- A call made before the callback is set waits until it is set;
- An error inside the callback is raised from the `Invoke` call;
- Arguments and return values follow the same rules as a [`RemoteEvent`](./remote-event.md).
