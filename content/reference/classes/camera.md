---
title: Camera
description: The view the local player sees the world through.
---

## Summary

`workspace.CurrentCamera` is the camera the local player views the world through. A `LocalScript` can move it. See the [Mouse & Camera guide](../../guides/mouse-and-camera.md).

```luau
local camera = workspace.CurrentCamera

camera.CameraType = Enum.CameraType.Scriptable
camera.CFrame = CFrame.lookAt(Vector3.new(0, 60, 80), Vector3.new(0, 0, 0))
camera.FieldOfView = 50
```

## Properties

- `CameraType` - [`Enum.CameraType`](../globals/enum.md), how the camera is controlled. With `Scriptable`, the default camera script stops moving the camera and it stays where scripts put it. Every other value uses the default camera that follows the character. Defaults to `Custom`;
- `CFrame` - [`CFrame`](../datatypes/cframe.md), the position and rotation of the camera. While `CameraType` is not `Scriptable`, the default camera overwrites it every frame;
- `FieldOfView` - `number` from `1` to `120`, the vertical field of view in degrees. Defaults to `70`;
- `ViewportSize` - [`Vector2`](../datatypes/vector2.md), read-only, the size of the game view in pixels;
- `NearPlaneZ` - `number`, read-only, the distance of the near clipping plane as a negative number. Anything closer is not drawn;
- `Name`, `ClassName`, `Parent`.

## Methods

- `ViewportPointToRay(x: number, y: number, depth: number?): Ray` - returns a [`Ray`](../datatypes/ray.md) from the camera through the pixel at `x`, `y`. `Origin` is moved forward by `depth`, which defaults to `0`. `Direction` has a length of `1`;
- `ScreenPointToRay(x: number, y: number, depth: number?): Ray` - the same as `ViewportPointToRay`.

## Notes

- The default camera is a `LocalScript` named `CameraController` in `StarterPlayerScripts`. Putting a child with that name in `StarterPlayerScripts` replaces it;
- While `CameraType` is `Scriptable`, mouse look and zoom do not move the camera. Movement keys still move the character relative to the camera's direction;
- In Vortex Studio, the `Camera` in `Workspace` sets the starting `CameraType` and `FieldOfView`.
