---
title: StarterPlayer
description: The default camera and character settings for every player.
---

## Summary

`StarterPlayer` holds the camera and character settings players start with. Changes the server makes replicate to every client.

```luau
local StarterPlayer = game:GetService("StarterPlayer")
StarterPlayer.CharacterWalkSpeed = 24
StarterPlayer.CameraMaxZoomDistance = 40
```

## Properties

- `CameraMaxZoomDistance` - `number` from `0.5` to `400`, how far in studs the camera can zoom out. Defaults to `128`;
- `CameraMinZoomDistance` - `number` from `0.5` to `400`, how close in studs the camera can zoom in. Defaults to `1`;
- `CameraMode` - [`Enum.CameraMode`](../globals/enum.md). `LockFirstPerson` keeps the camera in first person and turns zooming off. Defaults to `Classic`;
- `EnableMouseLockOption` - `boolean`, whether players can turn on shift lock. Setting it to `false` also turns shift lock off. Defaults to `true`;
- `CharacterWalkSpeed` - `number` from `0` to `1000`, the `WalkSpeed` given to new characters. Defaults to `16`;
- `CharacterJumpPower` - `number` from `0` to `1000`, the `JumpPower` given to new characters. Defaults to `50`;
- `NameDisplayDistance` - `number` from `0`, the starting `NameDisplayDistance` of every [`Player`](./player.md). Defaults to `100`;
- `HealthDisplayDistance` - `number` from `0`, the starting `HealthDisplayDistance` of every player. Defaults to `100`;
- `Name`, `ClassName`, `Parent`.

## Notes

- `CharacterWalkSpeed` and `CharacterJumpPower` apply to characters that spawn after the change. Existing characters keep the values on their [`Humanoid`](./humanoid.md);
- A change a `LocalScript` makes applies to that player only.
