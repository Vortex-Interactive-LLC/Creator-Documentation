---
title: HumanoidRootPart
description: The root part of a character.
---

## Summary

`HumanoidRootPart` is the [`Part`](./part.md) at the center of a [character](./character.md). It is a normal `Part` named `HumanoidRootPart`, not a separate class. The [`Humanoid`](./humanoid.md) moves it, and the limbs are welded to it.

```luau
local character = game:GetService("Players").LocalPlayer.Character
local root = character:WaitForChild("HumanoidRootPart")
print(root.Position, root.AssemblyLinearVelocity)
```

## Notes

- It has `Size` `2, 2, 1`, `Transparency` `1`, and `Anchored` set to `false`;
- It is the character's `PrimaryPart`, so `Character:GetPivot()` returns its pivot;
- Setting its `CFrame` or `Position` from a server `Script` moves the character.
