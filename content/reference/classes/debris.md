---
title: Debris
description: A service that destroys instances after a delay.
---
<!--
Debris
Revision 1
Written by TheJustDare on August 30th, 2026
-->

## Summary

`Debris` destroys an instance after a number of seconds without yielding the calling script. It works in a `Script` and a `LocalScript`.

```luau
local Debris = game:GetService("Debris")

local part = Instance.new("Part")
part.Parent = workspace
Debris:AddItem(part, 5)
```

## Methods

- `AddItem(item: Instance, lifetime: number?)` - destroys `item` after `lifetime` seconds. `lifetime` defaults to `10`. Does nothing when `item` is `nil`;
- `SetMaxItems(maxItems: number)` - does nothing. It exists so scripts that call it keep working.

## Notes

- An item that was already destroyed when its time comes is skipped;
- `AddItem(item, 0)` destroys `item` on the next frame.
