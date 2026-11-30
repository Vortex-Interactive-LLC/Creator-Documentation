---
title: ForceField
description: Protects a character from damage dealt with TakeDamage.
---

## Summary

While a `ForceField` is a child of a character, [`Humanoid:TakeDamage`](./humanoid.md) does nothing. A newly spawned character has one for a few seconds.

```luau
local forceField = Instance.new("ForceField")
forceField.Parent = character

task.wait(5)
forceField:Destroy()
```

## Properties

- `Visible` - `boolean`, whether the shield is drawn around the character. A hidden `ForceField` still blocks damage. Defaults to `true`;
- `Name`, `ClassName`, `Parent`.

## Notes

- Setting `Humanoid.Health` directly is not blocked by a `ForceField`;
- An `Explosion` does not kill a character with a `ForceField`.
