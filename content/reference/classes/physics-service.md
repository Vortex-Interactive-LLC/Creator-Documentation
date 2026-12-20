---
title: PhysicsService
description: A service that defines collision groups.
---

## Summary

`PhysicsService` defines collision groups. Every group collides with every other group until you change that. Only the server can register, rename, or change groups.

```luau
local PhysicsService = game:GetService("PhysicsService")

PhysicsService:RegisterCollisionGroup("Pets")
PhysicsService:RegisterCollisionGroup("Players")
PhysicsService:CollisionGroupSetCollidable("Pets", "Players", false)
```

## Methods

- `RegisterCollisionGroup(name: string)` - adds a group. The name is 1 to 100 characters and cannot contain `:` or `;`. Raises an error if the group exists or 27 groups are already registered;
- `UnregisterCollisionGroup(name: string)` - removes a group. `Default` cannot be removed;
- `RenameCollisionGroup(from: string, to: string)` - renames a group. `Default` cannot be renamed;
- `CollisionGroupSetCollidable(a: string, b: string, collidable: boolean)` - sets whether two groups collide. `Default` cannot be made to ignore itself;
- `CollisionGroupsAreCollidable(a: string, b: string): boolean` - returns whether two groups collide;
- `IsCollisionGroupRegistered(name: string): boolean` - returns whether the group exists;
- `GetRegisteredCollisionGroups(): { { name: string, id: number, mask: number } }` - returns every group. `mask` has bit `n` set when the group collides with the group whose `id` is `n`.

## Notes

- `Default` always exists;
- A part joins a group through its `CollisionGroup` property. A part in a group that is not collidable with the other part's group neither collides with it nor fires `Touched`;
- Pass `"Default"` to `CollisionGroupSetCollidable` to make a group ignore every part that is not in a group;
- A character is only filtered through its own parts' groups. Set `CollisionGroup` on each part of the character;
- Changing which groups collide while the game runs updates existing parts;
- `RaycastParams.CollisionGroup` and `OverlapParams.CollisionGroup` only find parts whose group collides with that group. A character walks on the floor groups its root part collides with.
