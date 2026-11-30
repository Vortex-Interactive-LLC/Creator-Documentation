---
title: Workspace
description: The service that holds every 3D instance in the world.
---

<!-- 
Workspace
Revision 1.2

Written by Kindtracker on September 19, 2026
-->

## Summary

`Workspace` holds the parts, models, and other 3D instances that are simulated and drawn. The `workspace` global refers to this service. Instances can still be loading when a script starts, so use `WaitForChild` to find them.

```luau
local result = workspace:Raycast(Vector3.new(0, 50, 0), Vector3.new(0, -100, 0))
if result then
	print(result.Instance.Name, result.Position)
end
```

## Properties

- `CurrentCamera` - [`Camera`](./camera.md) | `nil`, read-only, the camera the local player views the world through. See [Mouse & Camera](../../guides/mouse-and-camera.md);
- `Terrain` - [`Terrain`](./terrain.md), read-only, the terrain of the game;
- `Gravity` - `number`, the downward acceleration of unanchored parts and characters, in studs per second squared. Defaults to `196.2`;
- `GlobalWind` - [`Vector3`](../datatypes/vector3.md) from `-1000` to `1000` on each axis, the wind direction and speed in studs per second. Particles from a [`ParticleEmitter`](./particle-emitter.md) with `WindAffectsDrag` drift with it. Defaults to `0, 0, 0`;
- `ReplicationRate` - `number` from `15` to `60`, how many times per second the server sends updates to clients. Defaults to `20`;
- `Name`, `ClassName`, `Parent`.

## Methods

- `Raycast(origin: Vector3, direction: Vector3, params: RaycastParams?): RaycastResult?` - casts a ray from `origin` along `direction` and returns the first hit, or `nil`. See [`RaycastParams`](../datatypes/raycast-params.md) and [`RaycastResult`](../datatypes/raycast-result.md);
- `Spherecast(position: Vector3, radius: number, direction: Vector3, params: RaycastParams?): RaycastResult?` - sweeps a sphere from `position` along `direction` and returns the first hit, or `nil`. `radius` must be above `0` and at most `256`;
- `Blockcast(cframe: CFrame, size: Vector3, direction: Vector3, params: RaycastParams?): RaycastResult?` - sweeps a box of `size`, placed at `cframe`, along `direction` and returns the first hit, or `nil`. Each side of `size` must be above `0` and at most `512`;
- `GetServerTimeNow(): number` - returns the server's current Unix time in seconds. On a client, this is estimated from the connection to the server;
- every method of an [`Instance`](./instance.md) and a [`Model`](./model.md).

## Notes

- `direction` must not be zero. Its length is the distance of the cast;
- See [Raycasting](../../guides/raycasting.md).
