---
title: HumanoidDescription
description: Describes the look of a character, to apply to a Humanoid.
---

## Summary

A `HumanoidDescription` holds the colors, clothing, face, body type, and accessories of an avatar. Apply it to a character with [`Humanoid:ApplyDescription`](./humanoid.md#applydescription), or read the look of a character with [`Humanoid:GetAppliedDescription`](./humanoid.md#getapplieddescription).

```luau
local description = Instance.new("HumanoidDescription")
description.HeadColor = Color3.fromRGB(255, 204, 153)
description.HatAccessory = "1234567"
description.Shirt = 7654321

humanoid:ApplyDescription(description)
```

## Properties

- `HeadColor`, `TorsoColor`, `LeftArmColor`, `RightArmColor`, `LeftLegColor`, `RightLegColor` - [`Color3`](../datatypes/color3.md), the color of each body part. `HeadColor`, `LeftArmColor`, and `RightArmColor` default to white, `TorsoColor` to `143, 97, 227` in RGB, and the legs to `46, 38, 130` in RGB;
- `Face`, `Shirt`, `Pants` - `number`, the whole-number asset id of the face, shirt, and pants. `0` uses none. Default to `0`;
- `BodyType` - [`Enum.BodyType`](../globals/enum.md): `Male` or `Female`. Defaults to `Male`;
- `HatAccessory`, `HairAccessory`, `FaceAccessory`, `NeckAccessory`, `ShouldersAccessory`, `FrontAccessory`, `BackAccessory`, `WaistAccessory` - `string`, the asset ids of the accessories worn in that slot, separated by commas, such as `"1234567,7654321"`. An id that is not a whole number above `0` raises an error. Default to `""`;
- `Name`, `ClassName`, `Parent`.

## Notes

- `ApplyDescription` raises an error if one accessory id is in more than one property.
