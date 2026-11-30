---
title: BodyColors
description: The colors of a character's body parts.
---

## Summary

A `BodyColors` in a [character](./character.md) sets the color of each body part. A character is given one when it spawns or when a [`HumanoidDescription`](./humanoid-description.md) is applied.

```luau
local colors = character:FindFirstChildOfClass("BodyColors")
colors.TorsoColor3 = Color3.fromRGB(255, 0, 0)
```

## Properties

- `HeadColor3`, `LeftArmColor3`, `RightArmColor3`, `TorsoColor3`, `LeftLegColor3`, `RightLegColor3` - [`Color3`](../datatypes/color3.md), the color of each body part. `HeadColor3`, `LeftArmColor3`, and `RightArmColor3` default to white, `TorsoColor3` to `143, 97, 227` in RGB, and the legs to `46, 38, 130` in RGB;
- `Name`, `ClassName`, `Parent`.
