---
title: ConsumablePages
description: A list of a game's consumables on sale.
---

## Summary

A `ConsumablePages` holds the consumables of a game that are on sale. [`MarketplaceService:GetConsumablesAsync`](../classes/marketplace-service.md) returns one. All entries are on one page.

```luau
local pages = game:GetService("MarketplaceService"):GetConsumablesAsync()

for _, entry in pages:GetCurrentPage() do
    print(entry.Name, entry.PriceInVolts)
end
```

## Properties

- `IsFinished` - `boolean`, read-only, always `true`.

## Methods

- `GetCurrentPage(): { { ConsumableId: number, ProductId: number, DeveloperProductId: number, Name: string, Description: string, PriceInVolts: number } }` - returns the consumables on sale. `ProductId` and `DeveloperProductId` equal `ConsumableId`;
- `AdvanceToNextPageAsync()` - does nothing.
