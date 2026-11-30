---
title: Properties
description: Read and write instance properties safely in Vortex.
---

## Summary

Properties are the values stored on an instance, such as a part's `Size` or a light's `Color`. Each class has its own properties, listed on its reference page.

## Reading and writing

Properties are read with dot syntax and written with assignment.

```luau
local part = Instance.new("Part")
part.Transparency = 0.5
print(part.Transparency) --> 0.5
```

Read-only properties, such as `ClassName`, raise an error when assigned. A value of the wrong type also raises an error, and numbers outside a property's range are clamped.

## Children and unknown names

Reading a name that is not a property or method returns the child with that name. When there is no such child, it raises an error. `FindFirstChild` returns `nil` instead.

```luau
local door = workspace:FindFirstChild("Door")
if door then
	print(door.Name)
end
```

## Change signals

`Changed`, `GetPropertyChangedSignal`, and `GetAttributeChangedSignal` fire when a property or attribute changes, whether or not the instance has a parent. Assigning the value a property already holds does not fire them. See [Signals](../reference/datatypes/signal.md) and [Attributes](./attributes.md).
