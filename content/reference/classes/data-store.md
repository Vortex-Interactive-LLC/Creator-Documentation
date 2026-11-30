---
title: DataStore
description: A named store of values that persist between servers.
---

## Summary

A `DataStore` saves values under string keys. [`DataStoreService:GetDataStore`](./data-store-service.md) returns one. See the [DataStores guide](../../guides/datastores.md).

```luau
local store = game:GetService("DataStoreService"):GetDataStore("PlayerData")
local coins = store:IncrementAsync("player_" .. player.UserId, 10)
```

## Properties

- `Name` - `string`, the store name;
- `ClassName`, `Parent`.

## Methods

- `GetAsync(key: string): (any, DataStoreKeyInfo)` - returns the saved value and its [`DataStoreKeyInfo`](../datatypes/data-store-key-info.md), or `nil` for a key that was never saved;
- `SetAsync(key: string, value: any): string` - saves the value and returns its version;
- `UpdateAsync(key: string, transform: (old: any, info: DataStoreKeyInfo) -> any): (any, DataStoreKeyInfo)` - reads the key, passes the value to `transform`, and saves the result. Returning `nil` cancels the update. `transform` cannot yield;
- `IncrementAsync(key: string, delta: number?): (number, DataStoreKeyInfo)` - adds `delta` to a number and returns the result. `delta` defaults to `1`, and a missing key starts at `0`;
- `RemoveAsync(key: string): (any, DataStoreKeyInfo)` - deletes the key and returns the value it held.

## Notes

- Keys are 1 to 50 characters. Values can be numbers, strings, booleans, and tables of those, up to 4 MB;
- Every method yields until it has a result, and raises an error that starts with a numeric code when it fails.
