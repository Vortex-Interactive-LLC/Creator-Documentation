---
title: Accessory
description: An item such as a hat or hair worn by a character.
---

## Summary

An `Accessory` in a character makes the avatar wear one accessory. `AssetId` is the catalogue id of the accessory model. Add it with [`Humanoid:AddAccessory`](./humanoid.md#addaccessory), list the worn ones with [`Humanoid:GetAccessories`](./humanoid.md#getaccessories), and remove them with [`Humanoid:RemoveAccessories`](./humanoid.md#removeaccessories).

```luau
local accessory = Instance.new("Accessory")
accessory.AccessoryType = Enum.AccessoryType.Hat
accessory.AssetId = 366
humanoid:AddAccessory(accessory)
```

## Properties

- `AccessoryType` - [`Enum.AccessoryType`](../globals/enum.md), where the accessory is worn: `Hat`, `Hair`, `Face`, `Neck`, `Shoulder`, `Front`, `Back`, or `Waist`. `Unknown` is not drawn. Defaults to `Hat`;
- `AssetId` - `number`, the asset id of the accessory model. `0` is not drawn. Defaults to `0`;
- `Name`, `ClassName`, `Parent`.

## Notes

- The accessory is drawn from its model and follows the avatar's body;
- Accessories a character spawns with contain a `Handle` [`MeshPart`](./mesh-part.md) welded to the head or torso. Accessories added with `AddAccessory` have no `Handle`.
