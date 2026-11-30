---
title: LocalScript
description: Code that runs on a player's client.
---

## Summary

A `LocalScript` runs its code on the client of one player. It is used for GUIs, the camera, and input. `Players.LocalPlayer` is the player it runs for. See [Client and server](../../guides/client-server.md).

```luau
local Players = game:GetService("Players")
print("Hello,", Players.LocalPlayer.Name)
```

## Properties

- `Enabled` - `boolean`, whether the script runs. Setting it to `false` stops the script, and setting it back to `true` starts it again. Defaults to `true`;
- `Name`, `ClassName`, `Parent`.

## Notes

- A `LocalScript` runs while it is in `StarterPlayerScripts`, or inside the local player's character, `PlayerGui`, or `Backpack`;
- Contents of `StarterGui`, `StarterPack`, and `StarterCharacterScripts` are copied into those places, so a `LocalScript` placed there runs;
- Changes a `LocalScript` makes to the game stay on that client unless the engine replicates them, such as the movement of the player's character;
- `Source` cannot be read or set from a script.
