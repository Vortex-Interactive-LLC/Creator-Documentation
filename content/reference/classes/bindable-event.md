---
title: BindableEvent
description: A partially exposed local-event instance.
---

## Summary

A `BindableEvent` is a custom event that scripts on the same side of the game fire and listen to. It does not send anything between the server and clients; use a [`RemoteEvent`](./remote-event.md) for that. See [Bindable events](../../guides/bindable-events.md).

```luau
local event = Instance.new("BindableEvent")

event.Event:Connect(function(a, b)
	print(a, b) --> 1 2
end)

event:Fire(1, 2)
```

## Methods

- `Fire(...: any)` - fires `Event` with the arguments.

## Signals

- `Event(...: any)` - fires with the arguments passed to `Fire`.
