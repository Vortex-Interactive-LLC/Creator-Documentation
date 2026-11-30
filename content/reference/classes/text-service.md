---
title: TextService
description: Filters text shown to players and measures text.
---

## Summary

`TextService` filters text and measures text size. Chat is filtered automatically. Text that scripts show in GUIs is not, so text from players goes through `FilterStringAsync` first.

```luau
local TextService = game:GetService("TextService")

local ok, result = pcall(function()
    return TextService:FilterStringAsync(name, player.UserId)
end)
if ok then
    label.Text = result:GetNonChatStringForBroadcastAsync()
end
```

## Methods

- `FilterStringAsync(text: string, fromUserId: number, context: Enum.TextFilterContext?): TextFilterResult` - filters `text` written by `fromUserId`. `text` can be at most 512 characters, and `context` has no effect. Raises an error if the filter cannot be reached or the server sends more than 1000 requests in a minute. Nothing is blocked in Vortex Studio. Server only. Yields;
- `GetTextSize(text: string, fontSize: number, font: Enum.Font, frameSize: Vector2): Vector2` - returns the size in pixels of the text, wrapped at `frameSize.X`. `frameSize.Y` is ignored, and only the first 2000 characters are measured. Client only;
- `GetTextBoundsAsync(params: GetTextBoundsParams): Vector2` - returns the size in pixels of the text described by a [`GetTextBoundsParams`](./get-text-bounds-params.md). Client only;
- `GetFamilyInfoAsync(family: string): table` - returns `Name` and `Faces` (each with `Name`, `Weight`, `Style`) for a bundled font. Raises an error for an unknown family;
- `GetTextSizeOffsetAsync(fontSize: number, font: Font): number` - returns `0`.
