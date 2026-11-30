---
title: SoundService
description: Controls how sounds in the world are heard.
---

## Summary

`SoundService` holds settings for positional sounds and plays sounds for the local player only. See [`Sound`](./sound.md).

```luau
local SoundService = game:GetService("SoundService")
SoundService:PlayLocalSound(script.Parent.Click)
```

## Properties

- `RolloffScale` - `number` from `0` to `100`, how fast the volume of a positional sound falls off with distance. Larger values make sounds fade sooner. Defaults to `1`;
- `DistanceFactor` - `number` from `0.001` to `1000`. It is saved but has no effect. Defaults to `3.33`;
- `DopplerScale` - `number` from `0` to `10`. It is saved but has no effect. Defaults to `1`;
- `RespectFilteringEnabled` - `boolean`. It is saved but has no effect. Defaults to `false`;
- `Name`, `ClassName`, `Parent`.

## Methods

- `PlayLocalSound(sound: Sound)` - plays `sound` for the local player only. Client only.
