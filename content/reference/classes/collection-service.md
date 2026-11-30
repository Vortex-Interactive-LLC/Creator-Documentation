---
title: CollectionService
description: A service that finds instances by their tags.
---

## Summary

`CollectionService` finds the instances in the game that have a tag. Tags are added in Vortex Studio or with [`Instance:AddTag`](./instance.md). See [Tags](../../guides/tags.md).

```luau
local CollectionService = game:GetService("CollectionService")

local function setup(door)
	door.Transparency = 0.5
end

for _, door in CollectionService:GetTagged("Door") do
	setup(door)
end
CollectionService:GetInstanceAddedSignal("Door"):Connect(setup)
```

## Methods

- `GetTagged(tag: string): { Instance }` - returns every instance in the game with `tag`. Instances outside the game, such as ones with no parent, are not returned;
- `GetAllTags(): { string }` - returns every tag that at least one instance in the game has;
- `GetInstanceAddedSignal(tag: string): Signal` - returns a signal that fires with an instance when it gains `tag` while in the game, or enters the game with `tag`;
- `GetInstanceRemovedSignal(tag: string): Signal` - returns a signal that fires with an instance when it loses `tag`, leaves the game, or is destroyed;
- `AddTag(instance: Instance, tag: string)` - the same as `instance:AddTag(tag)`;
- `RemoveTag(instance: Instance, tag: string)` - the same as `instance:RemoveTag(tag)`;
- `HasTag(instance: Instance, tag: string): boolean` - the same as `instance:HasTag(tag)`;
- `GetTags(instance: Instance): { string }` - the same as `instance:GetTags()`.

## Signals

- `TagAdded(tag: string)` - fires when the first instance in the game gets `tag`;
- `TagRemoved(tag: string)` - fires when the last instance in the game with `tag` loses it.

## Notes

- The added and removed signals do not fire for instances that were already tagged when the signal was connected;
- Tags set by the server replicate to clients. Tags a client adds stay on that client, and are replaced if the server later changes that instance's tags.
