---
title: Mouse
description: The local player's mouse cursor.
---

## Summary

`Player:GetMouse()` returns the `Mouse` of the local player. It works only in a `LocalScript`, on `Players.LocalPlayer`. See the [Mouse & Camera guide](../../guides/mouse-and-camera.md).

```luau
local mouse = game:GetService("Players").LocalPlayer:GetMouse()

mouse.Button1Down:Connect(function()
	print(mouse.Target, mouse.Hit.Position)
end)
```

## Properties

- `X`, `Y` - `number`, read-only, the cursor position in pixels from the top-left of the game view;
- `ViewSizeX`, `ViewSizeY` - `number`, read-only, the size of the game view in pixels;
- `Hit` - [`CFrame`](../datatypes/cframe.md), read-only, the point in the world under the cursor;
- `Target` - [`Part`](./part.md) | `nil`, read-only, the part under the cursor;
- `TargetSurface` - [`Enum.NormalId`](../globals/enum.md), read-only, the face of `Target` under the cursor;
- `Origin` - [`CFrame`](../datatypes/cframe.md), read-only, the start of the cursor ray at the camera;
- `UnitRay` - [`Ray`](../datatypes/ray.md), read-only, the ray from the camera through the cursor, with a length of `1`;
- `TargetFilter` - [`Instance`](./instance.md) | `nil`, an instance whose descendants `Hit` and `Target` ignore. Defaults to `nil`;
- `Icon` - `number`, the asset id of the cursor image. `0` uses the normal cursor. Defaults to `0`;
- `Name`, `ClassName`.

## Signals

- `Button1Down()`, `Button1Up()` - fire when the left mouse button is pressed or released;
- `Button2Down()`, `Button2Up()` - fire when the right mouse button is pressed or released;
- `Move()` - fires when the cursor moves;
- `Idle()` - fires every frame in which the cursor does not move;
- `WheelForward()`, `WheelBackward()` - fire when the mouse wheel turns.

## Notes

- `Hit` and `Target` ignore the local player's character.
