---
title: DataStorePages
description: A sorted list of data store entries, read one page at a time.
---

## Summary

A `DataStorePages` holds sorted entries one page at a time. [`OrderedDataStore:GetSortedAsync`](../classes/ordered-data-store.md) returns one.

```luau
local pages = store:GetSortedAsync(false, 5)

while true do
    for _, entry in pages:GetCurrentPage() do
        print(entry.key, entry.value)
    end

    if pages.IsFinished then
        break
    end
    pages:AdvanceToNextPageAsync()
end
```

## Properties

- `IsFinished` - `boolean`, read-only, whether the current page is the last one.

## Methods

- `GetCurrentPage(): { { key: string, value: number } }` - returns the entries on the current page;
- `AdvanceToNextPageAsync()` - loads the next page. Does nothing once `IsFinished` is `true`. Yields.
