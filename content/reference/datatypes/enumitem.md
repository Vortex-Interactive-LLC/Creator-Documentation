---
title: EnumItem
description: An individual item in an enum
---

<!-- 
EnumItem
Revision 1

Written by Kindtracker on August 28th, 2026
-->

## Summary

An `EnumItem` is one value of an [`Enum`](./enum.md), such as `Enum.KeyCode.R`.

```luau
local key = Enum.KeyCode.R
print(key.Name) --> R
print(key == Enum.KeyCode.R) --> true
```

## Properties

- `Name` - `string`, read-only, the name of the item;
- `Value` - `number`, read-only, the number of the item;
- `EnumType` - [`Enum`](./enum.md), read-only, the enum the item belongs to.

## Operators

- `EnumItem == EnumItem` - returns whether both are the same item.
