---
title: Scripts and VMs
description: Learn how scripts execute Luau code and interact with the Vortex engine at runtime.
---

## Summary

Scripts hold Luau code. The engine compiles each script to bytecode and runs it in a Luau virtual machine (VM), and the code changes the game through the Vortex API.

## Script types

| Class | Runs on | Runs while it is in |
| --- | --- | --- |
| [`Script`](../reference/classes/script.md) | the server | the `Workspace`, `ServerScriptService`, or a tool in a player's `Backpack` |
| [`LocalScript`](../reference/classes/localscript.md) | each player's client | `StarterPlayerScripts`, or the local player's character, `PlayerGui`, or `Backpack` |
| [`ModuleScript`](../reference/classes/modulescript.md) | the side that calls `require` | runs only when required |

```luau
local part = Instance.new("Part")
part.Parent = workspace
```

## Execution

- The server runs every `Script` in one VM, and each client runs its `LocalScript` objects in its own VM;
- Code runs until it finishes or yields, such as with `task.wait` or `Signal:Wait`. Other scripts run while it is yielded;
- A script that runs too long without yielding is stopped with an error. See [Sandbox limits](./sandbox-limits.md);
- An error stops the thread it happens in, and is written to the output with the script name and line.

## Engine

Vortex runs on the Bevy engine. The Vortex API exposes the game's instances, datatypes, and services to Luau.
