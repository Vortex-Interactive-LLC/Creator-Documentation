---
title: Attributes
description: Store custom named values on any instance.
---

## Summary

Attributes are custom values stored on an instance under a name. Any instance can hold attributes, including a `Player` and a character. The methods are listed on the [`Instance`](../reference/classes/instance.md) page.

## Setting and reading

`SetAttribute` creates an attribute or changes it, and setting it to `nil` removes it. `GetAttribute` returns the value, or `nil` when the attribute is not set.

```luau
local part = workspace:WaitForChild("Part")

part:SetAttribute("Id", 1)
part:SetAttribute("Id", 2)
print(part:GetAttribute("Id")) --> 2

part:SetAttribute("Id", nil)
print(part:GetAttribute("Id")) --> nil
```

`GetAttributes` returns a table of every attribute, keyed by name.

```luau
for name, value in part:GetAttributes() do
	print(name, value)
end
```

## Listening for changes

`GetAttributeChangedSignal(name)` returns a signal for one attribute. `AttributeChanged` fires for every attribute and passes its name. Neither fires when an attribute is set to the value it already holds.

```luau
part:GetAttributeChangedSignal("Health"):Connect(function()
	print("Health is now", part:GetAttribute("Health"))
end)
```

## Value types

An attribute value can be a `boolean`, `number`, `string`, `Vector3`, `Vector2`, `CFrame`, `Color3`, `UDim`, `UDim2`, `Rect`, `NumberRange`, or `EnumItem`. An instance, a table, a `ColorSequence`, or a `NumberSequence` raises an error.

## Names

A name is 1 to 100 characters of letters, digits, `_`, `.`, `-`, and `/`, and cannot start with `VRTX`. The attributes of one instance can use at most 1 MB in total.

## Replication

Attributes set by a server `Script` reach every client that can see the instance. Attributes set by a `LocalScript` stay on that client.
