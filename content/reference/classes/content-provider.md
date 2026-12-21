---
title: ContentProvider
description: Waits for assets to be ready before you use them.
---

## Summary

`ContentProvider` waits for assets to load. It works in a `Script` and a `LocalScript`.

```luau
local ContentProvider = game:GetService("ContentProvider")

local sounds = {}
for _, child in workspace.Sounds:GetChildren() do
    if child:IsA("Sound") then
        table.insert(sounds, child)
    end
end

ContentProvider:PreloadAsync(sounds, function(contentId, status)
    print(contentId, status)
end)
print("ready")
```

## Properties

- `RequestQueueSize` - `number`, read-only, always `0`;
- `Name`, `ClassName`, `Parent`.

## Methods

- `PreloadAsync(assets: {any}, callback: ((contentId: string, status: Enum.AssetFetchStatus) -> ())?)` - waits until every [`Sound`](./sound.md) in `assets` has its length loaded, or for up to 10 seconds. Other items are treated as already loaded. If `callback` is given, it is called once per item with its id and `Enum.AssetFetchStatus.Success`, or `Enum.AssetFetchStatus.TimedOut` if the sound did not load in time. A sound loads only once it is approved and the game has access to it. See [Asset Privacy](../../guides/asset-privacy.md).
