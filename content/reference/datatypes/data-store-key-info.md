---
title: DataStoreKeyInfo
description: Information about the saved version of a data store key.
---

## Summary

A `DataStoreKeyInfo` describes a saved key. [`DataStore`](../classes/data-store.md) methods return it after the value, and `UpdateAsync` passes it to its callback.

## Properties

- `Version` - `string`, read-only, the version of the saved value, the same string `SetAsync` returned;
- `CreatedTime` - `number`, read-only, when the key was first saved, in Unix milliseconds;
- `UpdatedTime` - `number`, read-only, when the key was last saved, in Unix milliseconds.

## Methods

- `GetUserIds(): { number }` - returns an empty table;
- `GetMetadata(): { [string]: any }` - returns an empty table.
