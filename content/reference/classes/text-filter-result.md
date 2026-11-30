---
title: TextFilterResult
description: The result of TextService:FilterStringAsync.
---

## Summary

A `TextFilterResult` holds filtered text. [`TextService:FilterStringAsync`](./text-service.md) returns one.

## Methods

- `GetNonChatStringForBroadcastAsync(): string` - returns the filtered text for every player;
- `GetNonChatStringForUserAsync(toUserId: number): string` - returns the filtered text for one player;
- `GetChatForUserAsync(toUserId: number): string` - returns the filtered text for a chat message to one player.

## Notes

- All three return the same text. If any of it is blocked, the whole string becomes `#` characters.
