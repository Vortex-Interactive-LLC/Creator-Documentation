---
title: StarterGui
description: The service holding the GUIs given to every player.
---

## Summary

Every child of `StarterGui`, such as a [`ScreenGui`](./screen-gui.md), is copied into each player's [`PlayerGui`](./player-gui.md) when they join. See [Building GUIs](../../guides/gui.md).

## Notes

- A `ScreenGui` with `ResetOnSpawn` set to `true` is copied again each time the player's character respawns;
- Changing an object in `StarterGui` does not change the copies players already have;
- It has the properties and methods of an [`Instance`](./instance.md).
