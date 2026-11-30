---
title: MarketplaceService
description: A server-only service for prompting item, gamepass, and consumable purchases.
---

## Summary

`MarketplaceService` opens purchase windows, checks what players own, and grants consumable purchases. See the [Prompting Purchases guide](../../guides/marketplace-purchases.md), the [Gamepasses guide](../../guides/gamepasses.md), and the [Consumables guide](../../guides/consumables.md).

```luau
local MarketplaceService = game:GetService("MarketplaceService")

MarketplaceService:PromptPurchase(player, 1234)
```

## Methods

- `PromptPurchase(player: Player, itemId: number)` - opens the purchase window for a catalog item and returns immediately. `itemId` must be a whole number from `1` to `2147483647`;
- `PlayerOwnsAsset(player: Player, itemId: number): boolean` - returns whether the player owns the item. Server only. Yields;
- `GetProductInfo(id: number, infoType: Enum.InfoType?): table` - describes a catalog item, returning `Name`, `AssetType`, `PriceInVolts`, `IsForSale`, `IsLimited`, and `Creator` (`Id`, `Name`). With `Enum.InfoType.GamePass` or `Enum.InfoType.Consumable` it describes a gamepass or consumable instead, returning `Name`, `Description`, `PriceInVolts`, `IsForSale`, `GameId`, and `Creator` (`Id`, `Name`, `CreatorType`). Raises an error if it does not exist. Server only. Yields;
- `GetGamePassInfo(gamePassId: number): table` - describes a gamepass, returning the same table as `GetProductInfo` with `Enum.InfoType.GamePass`. Raises an error if it does not exist. Server only. Yields;
- `PromptGamePassPurchase(player: Player, gamePassId: number)` - opens the purchase window for a gamepass and returns immediately;
- `UserOwnsGamePassAsync(user: Player | number, gamePassId: number): boolean` - returns whether the user owns the gamepass. `user` is a user id or a player. In a `LocalScript`, only the local player can be checked. Yields;
- `PromptConsumablePurchase(player: Player, consumableId: number)` - opens the purchase window for a consumable and returns immediately. The prompt finishes with `unavailable` if `ProcessConsumableReceipt` is not set. `PromptProductPurchase` is the same method;
- `GetConsumableInfo(consumableId: number): table` - describes a consumable, returning the same table as `GetProductInfo` with `Enum.InfoType.Consumable`. Raises an error if it does not exist. Server only. Yields;
- `GetConsumablesAsync(): Instance` - returns a pages object for the game's consumables on sale. `GetCurrentPage()` returns an array of tables with `ConsumableId`, `Name`, `Description`, and `PriceInVolts`. Entries also have `ProductId` and `DeveloperProductId`, the same as `ConsumableId`. `GetDeveloperProductsAsync` is the same method. Server only. Yields.

## Callbacks

- `ProcessConsumableReceipt(receipt: table): Enum.ConsumableDecision | boolean` - the function that grants consumable purchases. Returning `Enum.ConsumableDecision.Granted` confirms the receipt. Any other result leaves it open, and it is delivered again. `ProcessReceipt` is the same callback. The receipt table has `PurchaseId`, `PlayerId`, `ConsumableId`, `ProductId` (the same as `ConsumableId`), `PlaceIdWherePurchased`, and `CurrencySpent`. Server only.

## Signals

- `PromptPurchaseFinished(player: Player, itemId: number, purchased: boolean, result: string)` - fires once for every prompt. `result` is `purchased`, `cancelled`, `expired`, `owned`, `insufficient_funds`, `limited`, or `unavailable`;
- `PromptGamePassPurchaseFinished(player: Player, gamePassId: number, purchased: boolean, result: string)` - fires once for every gamepass prompt. `result` is `purchased`, `cancelled`, `expired`, `owned`, `insufficient_funds`, or `unavailable`;
- `PromptConsumablePurchaseFinished(player: Player, consumableId: number, purchased: boolean, result: string)` - fires once for every consumable prompt. `result` is `purchased`, `cancelled`, `expired`, `insufficient_funds`, or `unavailable`;
- `PromptProductPurchaseFinished(userId: number, consumableId: number, purchased: boolean)` - fires with `PromptConsumablePurchaseFinished`.

## Notes

- In a `LocalScript`, the prompt methods work only for the local player.
