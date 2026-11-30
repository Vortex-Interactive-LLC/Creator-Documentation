---
title: Seat
description: A part a character can sit on.
---

## Summary

A `Seat` is a [`Part`](./part.md) that a character sits on when it touches it. See the [Seats guide](../../guides/seats.md).

```luau
local seat = Instance.new("Seat")
seat.Anchored = true
seat.Parent = workspace

seat:GetPropertyChangedSignal("Occupant"):Connect(function()
    print(seat.Occupant)
end)
```

## Properties

- `Occupant` - [`Humanoid`](./humanoid.md) | `nil`, read-only, the humanoid sitting in the seat;
- `Disabled` - `boolean`, whether sitting is blocked. Setting it to `true` removes the occupant. Defaults to `false`;
- every property of a [`Part`](./part.md).

## Methods

- `Sit(humanoid: Humanoid)` - seats the character of `humanoid`. In a `LocalScript`, it works only for the local player's character. The seat must be in the `Workspace`, and the occupancy rules below apply;
- every method of a [`Part`](./part.md).

## Notes

- The server decides who sits. A seat holds one character, and a character sits in one seat;
- The occupant is removed when they die. A sit request from more than about 12 studs away is rejected;
- `Humanoid.SeatPart` and `Humanoid.Seated` report the same state from the character's side.
