---
title: Connection
description: Represents a callback connected to a Signal.
---

## Summary

A `Connection` is returned by [`Signal:Connect`](./signal.md) and `Signal:Once`. It stops the function from running on later fires.

```luau
local connection = workspace.ChildAdded:Connect(function(child)
	print(child.Name, "added")
end)

connection:Disconnect()
print(connection.Connected) --> false
```

## Properties

- `Connected` - `boolean`, whether the function still runs when the signal fires.

## Methods

- `Disconnect()` - stops the function from running on later fires and sets `Connected` to `false`.

## Notes

- A `Once` connection is disconnected after its first fire;
- Destroying an instance disconnects the connections to its signals.
