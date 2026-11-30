---
title: Script
description: Code that runs on the server.
---

## Summary

A `Script` runs its code on the server. The global `script` refers to the running `Script`. See [Scripts and VMs](../../guides/scripts-and-vms.md) and [Client and server](../../guides/client-server.md).

```luau
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	print(player.Name, "joined")
end)
```

## Properties

- `Enabled` - `boolean`, whether the script runs. Setting it to `false` stops the script, and setting it back to `true` starts it again. Defaults to `true`;
- `Name`, `ClassName`, `Parent`.

## Notes

- A `Script` runs while it is in the `Workspace`, in `ServerScriptService`, or in a [`Tool`](./tool.md) in a player's `Backpack`;
- A running script keeps running when its `Parent` is set to `nil`, and stops when it is destroyed;
- `Source` cannot be read or set from a script. Code is written in Vortex Studio.
