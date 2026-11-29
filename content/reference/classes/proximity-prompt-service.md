---
title: ProximityPromptService
description: Signals for every proximity prompt in the game, and switches that apply to all of them.
---

## Summary

`ProximityPromptService` fires the signals of every [`ProximityPrompt`](./proximity-prompt.md) in the game, so one script can handle all of them. It is a service, so get it with `game:GetService("ProximityPromptService")`.

### Example

```luau
local ProximityPromptService = game:GetService("ProximityPromptService")

ProximityPromptService.PromptTriggered:Connect(function(prompt, player)
    print(player.Name, "used", prompt.ActionText)
end)
```

## Properties

- `Enabled` - `boolean`, when `false` no prompt is shown or triggered. Defaults to `true`;
- `MaxPromptsVisible` - `number` from `0` to `64`, how many prompts a player sees at once. Defaults to `16`;
- `Name`, `ClassName`, `Parent`.

## Signals

- `PromptTriggered` - passes the `ProximityPrompt` and the [`Player`](./player.md) who triggered it;
- `PromptTriggerEnded` - passes the prompt and the player who released the key after triggering;
- `PromptButtonHoldBegan` - passes the prompt and the player who started holding the key;
- `PromptButtonHoldEnded` - passes the prompt and the player who stopped holding the key;
- `PromptShown` - fires in a `LocalScript`, passing the prompt and the `Enum.ProximityPromptInputType` in use;
- `PromptHidden` - fires in a `LocalScript`, passing the prompt.

## Notes

- The first four signals fire on both the server and the triggering player's client;
- `PromptShown` and `PromptHidden` only fire on the client that sees the prompt.
