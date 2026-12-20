---
title: Raycasting
description: Find what is in front of a point by casting a ray.
---
`workspace:Raycast(origin, direction, params)` casts a ray and returns the first thing it hits.

```luau
local origin = Vector3.new(0, 5, 0)
local direction = Vector3.new(0, 0, -40)

local result = workspace:Raycast(origin, direction)
if result then
    print("hit", result.Instance.Name, "at", result.Position)
end
```

`direction` is a vector, and its length is the distance the ray travels. In this example the ray reaches 40 studs. Returning `nil` means nothing was hit. A zero-length direction raises an error.

## The result

A [`RaycastResult`](../reference/datatypes/raycast-result.md) has:

- `Instance` - the part or terrain that was hit;
- `Position` - the point of impact;
- `Normal` - the direction the surface faces at that point;
- `Distance` - how far the ray travelled before hitting;
- `Material` - the material at the hit.

## Ignoring or limiting what is hit

Pass a [`RaycastParams`](../reference/datatypes/raycast-params.md) as the third argument. A table with the same fields also works.

```luau
local params = RaycastParams.new()
params.FilterDescendantsInstances = { workspace.Wall, player.Character }
params.FilterType = Enum.RaycastFilterType.Exclude

local result = workspace:Raycast(origin, direction, params)
```

With `Exclude`, the listed instances and their descendants are ignored. With `Include`, only they can be hit. `IgnoreWater` skips terrain water, and `RespectCanCollide` skips parts with `CanCollide` set to `false`.

Set `CollisionGroup` to a group registered with [`PhysicsService`](../reference/classes/physics-service.md) to hit only parts whose group collides with it:

```lua
local PhysicsService = game:GetService("PhysicsService")
PhysicsService:RegisterCollisionGroup("Projectiles")
PhysicsService:CollisionGroupSetCollidable("Projectiles", "Pets", false)

params.CollisionGroup = "Projectiles"
```

## Shape casts

`workspace:Spherecast(position, radius, direction, params)` and `workspace:Blockcast(cframe, size, direction, params)` sweep a sphere or a box instead of a thin ray, and return the first hit the same way. See [`Workspace`](../reference/classes/workspace.md).

## Casting from the camera

In a `LocalScript`, combine a ray from the camera with `Raycast` to find what the cursor points at. See [Mouse & Camera](./mouse-and-camera.md).
