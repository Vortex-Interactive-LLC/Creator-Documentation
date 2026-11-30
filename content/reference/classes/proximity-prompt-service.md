---
title: ProximityPromptService
description: Signals for every proximity prompt in the game, and switches that apply to all of them.
---

## Summary

`ProximityPromptService` fires the signals of every [`ProximityPrompt`](./proximity-prompt.md) in the game, so one script can handle all of them.

```luau
local ProximityPromptService = game:GetService("ProximityPromptService")

ProximityPromptService.PromptTriggered:Connect(function(prompt, player)
    print(player.Name, "used", prompt.ActionText)
end)
```

## Properties

- `Enabled` - `boolean`, whether prompts are shown and can be triggered. Defaults to `true`;
- `MaxPromptsVisible` - `number` from `0` to `64`, how many prompts a player sees at once. Defaults to `16`;
- `Name`, `ClassName`, `Parent`.

## Signals

- `PromptTriggered(prompt: ProximityPrompt, player: Player)` - fires when a prompt's `Triggered` fires;
- `PromptTriggerEnded(prompt: ProximityPrompt, player: Player)` - fires when a prompt's `TriggerEnded` fires;
- `PromptButtonHoldBegan(prompt: ProximityPrompt, player: Player)` - fires when a prompt's `PromptButtonHoldBegan` fires;
- `PromptButtonHoldEnded(prompt: ProximityPrompt, player: Player)` - fires when a prompt's `PromptButtonHoldEnded` fires;
- `PromptShown(prompt: ProximityPrompt, inputType: Enum.ProximityPromptInputType)` - fires on the client when a prompt is shown to the local player;
- `PromptHidden(prompt: ProximityPrompt)` - fires on the client when a prompt is hidden.

## Notes

- The first four signals fire on the server and on the triggering player's client.
