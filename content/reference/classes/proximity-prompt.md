---
title: ProximityPrompt
description: Shows an interaction prompt near its parent when a player is close.
---

## Summary

A `ProximityPrompt` inside a `Part` or an `Attachment` shows a prompt to nearby players. The player presses a key (optionally holding it) to trigger it, and scripts react to `Triggered`. Prompts work only while the parent is in the `Workspace`. See [`ProximityPromptService`](./proximity-prompt-service.md).

```luau
local prompt = Instance.new("ProximityPrompt")
prompt.ActionText = "Open"
prompt.ObjectText = "Door"
prompt.HoldDuration = 0.5
prompt.Parent = workspace.Door

prompt.Triggered:Connect(function(player)
    print(player.Name, "opened the door")
end)
```

## Properties

- `ActionText` - `string`, what pressing the key does. Defaults to `"Interact"`;
- `ObjectText` - `string`, the name of the thing being interacted with. Defaults to `""`;
- `Enabled` - `boolean`, whether the prompt can be shown and triggered. Defaults to `true`;
- `HoldDuration` - `number` from `0`, how many seconds the key must be held before `Triggered` fires. `0` triggers on press. Defaults to `0`;
- `KeyboardKeyCode` - [`Enum.KeyCode`](../globals/enum.md), the key that triggers the prompt. Defaults to `E`;
- `MaxActivationDistance` - `number` from `0`, how close in studs the player's character must be. Defaults to `10`;
- `RequiresLineOfSight` - `boolean`, whether the prompt is hidden when something solid is between the camera and the prompt. Defaults to `true`;
- `Exclusivity` - [`Enum.ProximityPromptExclusivity`](../globals/enum.md), how prompts that share a key are shown. `OnePerButton` shows only the nearest prompt per key, `OneGlobally` shows only the nearest prompt overall, `AlwaysShow` always shows it. Defaults to `OnePerButton`;
- `Style` - [`Enum.ProximityPromptStyle`](../globals/enum.md). `Default` draws the built-in prompt, and `Custom` draws nothing so scripts can draw their own with `PromptShown` and `PromptHidden`. Defaults to `Default`;
- `UIOffset` - [`Vector2`](../datatypes/vector2.md), an offset in pixels for the built-in prompt. Defaults to `0, 0`;
- `ClickablePrompt` - `boolean`, whether clicking the built-in prompt triggers it. Defaults to `true`;
- `Name`, `ClassName`, `Parent`.

## Signals

- `Triggered(player: Player)` - fires when a player completes the press or hold;
- `TriggerEnded(player: Player)` - fires when that player releases the key after triggering;
- `PromptButtonHoldBegan(player: Player)` - fires when a player starts holding the key, when `HoldDuration` is above `0`;
- `PromptButtonHoldEnded(player: Player)` - fires when a player stops holding the key or leaves the prompt, when `HoldDuration` is above `0`;
- `PromptShown(inputType: Enum.ProximityPromptInputType)` - fires on the local player's client when the prompt becomes available to them;
- `PromptHidden()` - fires on the local player's client when the prompt stops being available.

## Notes

- `Triggered`, `TriggerEnded`, and the hold signals fire on the server and on the triggering player's client. The server fires them only when the player's character is within `MaxActivationDistance` plus a small allowance;
- [`ProximityPromptService`](./proximity-prompt-service.md) fires the same signals for every prompt in the game.
