---
title: Random
description: A random number generator that can be given a seed.
---

## Summary

A `Random` makes random numbers. Two generators made with the same seed give the same numbers in the same order.

```luau
local rng = Random.new(42)
print(rng:NextInteger(1, 6))
print(rng:NextNumber(0, 10))

local loot = { "Sword", "Shield", "Potion" }
rng:Shuffle(loot)

local same = Random.new(42)
print(same:NextInteger(1, 6)) -- the same as the first roll above
```

## Constructors

- `Random.new(seed: number?): Random` - returns a generator. Without a seed, it starts from a random one. Raises an error if the seed is not a finite number.

## Methods

- `NextNumber(): number` - returns a number from `0` up to but not including `1`;
- `NextNumber(min: number, max: number): number` - returns a number from `min` up to but not including `max`. Raises an error if only one of the two is given, or if `min` is greater than `max`;
- `NextInteger(min: number, max: number): number` - returns a whole number from `min` to `max`, including both. Raises an error if `min` is greater than `max`;
- `NextUnitVector(): Vector3` - returns a `Vector3` of length `1` pointing in a random direction;
- `Shuffle(list: { any })` - puts the items of `list` in a random order. The table is changed in place;
- `Clone(): Random` - returns a new generator in the same state. Both then give the same numbers.
