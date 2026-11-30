---
title: UserGameSettings
description: Reports the player's own game settings.
---

## Summary

`UserGameSettings` holds the settings of the local player. It is used from a `LocalScript`, and its contents are not replicated.

## Properties

- `MouseSensitivity` - `number`, read-only, how sensitive the mouse is when the camera is turned with it. Defaults to `1`;
- `ControlMode` - [`Enum.ControlMode`](../globals/enum.md), read-only. `MouseLockSwitch` lets the player turn shift lock on and off, and `Classic` does not. Defaults to `MouseLockSwitch`;
- `RotationType` - [`Enum.RotationType`](../globals/enum.md): `MovementRelative` turns the character toward the direction it walks, and `CameraRelative` keeps the character facing where the camera faces. Defaults to `MovementRelative`;
- `Name`, `ClassName`, `Parent`.
