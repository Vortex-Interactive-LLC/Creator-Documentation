---
title: StarterCharacterScripts
description: The service whose contents are copied into every character.
---

## Summary

Every archivable child of `StarterCharacterScripts` is copied into each player's [character](./character.md) when it spawns. A [`LocalScript`](./localscript.md) or [`Script`](./script.md) placed here runs once per character and is removed with it. For scripts that run once per player, use [`StarterPlayerScripts`](./starter-player-scripts.md).

## Notes

- A child named `Health` replaces the default script that regenerates health;
- It has the properties and methods of an [`Instance`](./instance.md).
