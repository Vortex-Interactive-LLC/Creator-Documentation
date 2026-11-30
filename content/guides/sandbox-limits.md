---
title: Sandbox Limits
description: The globals and system APIs that scripts cannot use.
---

## Summary

Scripts run in a sandbox. They can use the standard Luau libraries and the Vortex API, and cannot read files, load native code, or make network requests.

## Libraries

- The standard Luau libraries are available. See [Runtime standard libraries](../reference/globals/legacy.md);
- `io` and `package` do not exist, and `os` has only `os.time`, `os.clock`, `os.date`, and `os.difftime`;
- `require` loads only [`ModuleScript`](../reference/classes/modulescript.md) instances.

## Services

- `HttpService`, `TeleportService`, and `InsertService` do not exist. `game:GetService` raises an error for them;
- [`DataStoreService`](../reference/classes/data-store-service.md), [`BadgeService`](../reference/classes/badge-service.md), and most of [`MarketplaceService`](../reference/classes/marketplace-service.md) work only in a server `Script`;
- The `Instance` global has only `Instance.new`.

## Limits

- Each script's memory and run time are limited. A script that runs too long without yielding is stopped with an error.
