---
title: TextChatService
description: A server-only service for showing chat bubbles.
---

## Summary

`TextChatService` shows chat bubbles from scripts. It works only in a server `Script`.

```luau
local TextChatService = game:GetService("TextChatService")

TextChatService:DisplayBubble(workspace.Shopkeeper, "Welcome!")
```

## Methods

- `DisplayBubble(adornee: Instance, message: string)` - shows a chat bubble over a part or character for every player and returns immediately. `message` is cut to 120 characters and filtered like chat, so blocked words show as `#` characters.

## Notes

- If the filter cannot be reached, or the server is over its limit of 1000 filter requests a minute, no bubble is shown and a warning is written to the output;
- A bubble lasts about 12 seconds, and up to 3 show over one adornee at a time.
