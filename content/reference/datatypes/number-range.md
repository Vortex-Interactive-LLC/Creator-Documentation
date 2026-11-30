---
title: NumberRange
description: A minimum and a maximum number.
---

## Summary

A `NumberRange` holds a minimum and a maximum. Properties such as a `ParticleEmitter`'s `Lifetime` and `Speed` use it to pick a random value between the two for every particle.

```luau
local range = NumberRange.new(1, 3)
print(range.Min, range.Max) --> 1 3
```

## Constructors

- `NumberRange.new(value: number): NumberRange` - returns a range where `Min` and `Max` are both `value`;
- `NumberRange.new(min: number, max: number): NumberRange` - returns a range. Raises an error if `min` is greater than `max`.

## Properties

- `Min` - `number`, read-only, the lowest value;
- `Max` - `number`, read-only, the highest value.

## Operators

- `NumberRange == NumberRange` - returns whether both ends are equal.
