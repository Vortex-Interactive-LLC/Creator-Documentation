---
title: StarterPlayerScripts
description: The service that holds LocalScripts that run once per player.
---

## Summary

A [`LocalScript`](./localscript.md) in `StarterPlayerScripts` runs on each player's client when they join, and keeps running until they leave. It does not restart when the character respawns. For scripts that run once per character, use [`StarterCharacterScripts`](./starter-character-scripts.md).

```luau
-- LocalScript in StarterPlayerScripts
local Players = game:GetService("Players")
print("Joined as", Players.LocalPlayer.Name)
```

## Notes

- A `Script` here does not run;
- Vortex adds `CharacterController` and `CameraController` scripts here unless children with those names already exist. They move the character and the camera;
- It has the properties and methods of an [`Instance`](./instance.md).
