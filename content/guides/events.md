---
title: Events
description: Connect to and handle runtime signals in Vortex.
---
## Summary

Signals let you respond to runtime events by connecting callbacks to a `Signal`. Use `:Connect` to listen for updates, `:Once` or `:Wait` for one-time handling, and disconnect listeners when they are no longer needed.

## Signals

Events are represented by [`Signal`](../reference/datatypes/signal.md) values. Connect a callback with `:Connect`, keep the returned [`Connection`](../reference/datatypes/connection.md), and disconnect it when the listener is no longer needed.

```luau
local connection = game:GetService("RunService").Heartbeat:Connect(function(deltaTime)
    print(deltaTime)
end)

connection:Disconnect()
```

`Once` connects for the next fire only, and `Wait` yields until the next fire and returns its arguments.

## Delivery limits

Scripts cannot fire an instance's signals; use a [`BindableEvent`](./bindable-events.md) for a custom event. Instance change signals (`Changed`, `GetPropertyChangedSignal`, `GetAttributeChangedSignal`) fire when the property or attribute changes, whether or not the instance has a parent yet. Some signals only exist in one context: for example, [`UserInputService`](../reference/classes/user-input-service.md) is available only in a `LocalScript`, and `OnServerEvent` only fires on the server.

See the reference page for each class to confirm which context an event fires in.
