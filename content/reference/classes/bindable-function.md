---
title: BindableFunction
description: A function one script can define and another script on the same side can call.
---

## Summary

A `BindableFunction` lets a script call a function that another script on the same side of the game defines, and get its return values. It does not call between the server and clients; use a [`RemoteFunction`](./remote-function.md) for that.

```luau
local add = Instance.new("BindableFunction")

add.OnInvoke = function(a, b)
	return a + b, "done"
end

print(add:Invoke(2, 3)) --> 5 done
```

## Methods

- `Invoke(...: any): ...any` - calls `OnInvoke` with the arguments and returns its results.

## Callbacks

- `OnInvoke(...: any): ...any` - the function `Invoke` calls.

## Notes

- An error inside `OnInvoke` is raised from the `Invoke` call;
- `Invoke` yields until `OnInvoke` is assigned, and raises an error if the `BindableFunction` is destroyed while it waits.
