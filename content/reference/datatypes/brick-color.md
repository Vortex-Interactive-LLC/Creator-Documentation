---
title: BrickColor
description: A named color from a fixed palette.
---

## Summary

A `BrickColor` is one color from a fixed palette of named colors. Older scripts use it to color parts. New scripts should use [`Color3`](./color3.md) with `Part.Color`.

```luau
local part = workspace.Part
part.BrickColor = BrickColor.new("Bright red")
print(part.BrickColor.Name) --> Bright red
print(part.BrickColor.Number) --> 21

part.BrickColor = BrickColor.new(Color3.fromRGB(10, 100, 170)) -- the nearest palette color
part.BrickColor = BrickColor.Random()
```

## Constructors

- `BrickColor.new(name: string): BrickColor` - returns the color with that name. The name is not case sensitive. An unknown name gives `Medium stone grey`;
- `BrickColor.new(number: number): BrickColor` - returns the color with that palette number. An unknown number gives `Medium stone grey`;
- `BrickColor.new(color: Color3): BrickColor` - returns the palette color nearest to `color`;
- `BrickColor.new(r: number, g: number, b: number): BrickColor` - the same, from components from `0` to `1`;
- `BrickColor.palette(index: number): BrickColor` - returns the color at a position in the palette, counting from `0`. Raises an error if the index is out of range;
- `BrickColor.Random(): BrickColor` - returns a random palette color;
- `BrickColor.White()`, `Gray()`, `DarkGray()`, `Black()`, `Red()`, `Yellow()`, `Green()`, and `Blue()` - return common colors.

## Properties

- `Name` - `string`, the name of the color;
- `Number` - `number`, the palette number of the color;
- `Color` - [`Color3`](./color3.md), the color as a `Color3`;
- `R`, `G`, `B` - `number`, the red, green, and blue components from `0` to `1`.

## Operators

- `BrickColor == BrickColor` - returns whether both are the same palette color.
