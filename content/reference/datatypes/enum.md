---
title: Enum
description: A data type that represents an enum
---

<!-- 
Enum
Revision 1

Written by Kindtracker on August 28th, 2026
-->

## Summary

An `Enum` is a list of named values, such as `Enum.KeyCode` or `Enum.Material`. Each value is an [`EnumItem`](./enumitem.md). The `Enum` global holds every enum. See the [enum list](../globals/enum.md).

```luau
local key = Enum.KeyCode:FromName("Space")
for _, material in Enum.Material:GetEnumItems() do
	print(material.Name)
end
```

## Methods

- `GetEnumItems(): { EnumItem }` - returns every item of the enum;
- `FromName(name: string): EnumItem?` - returns the item named `name`, or `nil`;
- `FromValue(value: number): EnumItem?` - returns the item with `value`, or `nil`.

## Notes

- `Enum:GetEnums()` returns every enum.
