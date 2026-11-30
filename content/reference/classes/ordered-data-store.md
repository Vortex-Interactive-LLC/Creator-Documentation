---
title: OrderedDataStore
description: A data store of integers that can be read in sorted order.
---

## Summary

An `OrderedDataStore` is a [`DataStore`](./data-store.md) whose values are integers that can be read in sorted order. [`DataStoreService:GetOrderedDataStore`](./data-store-service.md) returns one. See the [DataStores guide](../../guides/datastores.md).

```luau
local scores = game:GetService("DataStoreService"):GetOrderedDataStore("TopScores")
scores:SetAsync("player_1", 250)

for _, entry in scores:GetSortedAsync(false, 10):GetCurrentPage() do
    print(entry.key, entry.value)
end
```

## Properties

- `Name` - `string`, the store name;
- `ClassName`, `Parent`.

## Methods

- `GetAsync`, `SetAsync`, `UpdateAsync`, `IncrementAsync`, `RemoveAsync` - the same as on a `DataStore`, except that they return only the value and never a `DataStoreKeyInfo`, and `SetAsync` returns nothing. A value that is not an integer raises an error;
- `GetSortedAsync(ascending: boolean, pageSize: number, minValue: number?, maxValue: number?): DataStorePages` - returns the entries in sorted order, `pageSize` (1 to 100) at a time. `minValue` and `maxValue` limit the range.
