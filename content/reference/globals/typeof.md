---
title: typeof
description: Returns the type of a value as a string.
---

## Summary

`typeof(value)` returns the type of `value` as a string. Unlike `type`, it returns the name of Vortex datatypes.

```luau
print(typeof(5)) --> number
print(typeof(Vector3.new())) --> Vector3
print(typeof(workspace)) --> Instance
print(typeof(Enum.Material.Plastic)) --> EnumItem
```

## Results

| Value | Result |
| --- | --- |
| a number, string, boolean, `nil`, function, table, or thread | `number`, `string`, `boolean`, `nil`, `function`, `table`, or `thread` |
| a datatype, such as `Vector3`, `CFrame`, `Color3`, `UDim2`, or `TweenInfo` | the datatype name |
| any instance, including `game` and every service | `Instance` |
| an enum item, such as `Enum.Material.Plastic` | `EnumItem` |
| an enum, such as `Enum.Material` | `Enum` |
