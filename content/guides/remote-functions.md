---
title: Remote Functions
description: Current RemoteFunction support and limitations in Vortex.
---

## Summary

A [`RemoteFunction`](../reference/classes/remote-function.md) lets a client call a function on the server and wait for its result. The server can also call a function on one client.

## Calling the server

Put a `RemoteFunction` in [`ReplicatedStorage`](../reference/classes/replicated-storage.md). The server sets `OnServerInvoke`, and a `LocalScript` calls `InvokeServer`. The calling player is the first argument on the server.

```luau
-- Script
local getCoins = game:GetService("ReplicatedStorage"):WaitForChild("GetCoins")

getCoins.OnServerInvoke = function(player)
	return player:GetAttribute("Coins") or 0
end
```

```luau
-- LocalScript
local getCoins = game:GetService("ReplicatedStorage"):WaitForChild("GetCoins")
print("coins:", getCoins:InvokeServer())
```

## Notes

- `InvokeServer` yields until the server returns. A call made before `OnServerInvoke` is set waits for it;
- An error inside `OnServerInvoke` is raised from `InvokeServer`;
- For one-way messages, use a [`RemoteEvent`](./remote-events.md).
