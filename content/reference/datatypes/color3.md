---
title: Color3
description: A color made of red, green, and blue.
---
<!-- 
Color3
Revision 1
Written by Kindtracker on August 28th, 2026
-->

## Summary

A `Color3` holds red, green, and blue components from `0` to `1`. Part colors, lights, and GUIs use it.

```luau
local orange = Color3.fromRGB(255, 128, 0)
local same = Color3.new(1, 128 / 255, 0)
local purple = Color3.fromRGB(255, 0, 0):Lerp(Color3.fromRGB(0, 0, 255), 0.5)

local fromHex = Color3.fromHex("#ff8000")
local red = Color3.fromHSV(0, 1, 1)
local h, s, v = orange:ToHSV()

workspace.Part.Color = orange
```

## Constructors

- `Color3.new(r: number?, g: number?, b: number?): Color3` - returns a color from components from `0` to `1`. Missing components are `0`;
- `Color3.fromRGB(r: number?, g: number?, b: number?): Color3` - returns a color from components from `0` to `255`. Missing components are `0`;
- `Color3.fromHSV(h: number?, s: number?, v: number?): Color3` - returns a color from hue, saturation, and value, each from `0` to `1`. Hue wraps around, so `1` is the same as `0`. Missing components are `0`;
- `Color3.fromHex(hex: string): Color3` - returns a color from a hex string such as `"#ff8000"`, `"ff8000"`, or `"#f80"`. Raises an error if the string is not a valid hex color.

## Properties

- `R`, `G`, `B` - `number`, the red, green, and blue components from `0` to `1`.

## Methods

- `Lerp(goal: Color3, alpha: number): Color3` - returns the color `alpha` of the way to `goal`, blending each component;
- `ToHSV(): (number, number, number)` - returns the hue, saturation, and value, each from `0` to `1`;
- `ToHex(): string` - returns the color as six hex digits without a `#`, such as `"FF8000"`.

## Operators

- `Color3 == Color3` - returns whether every component is equal.
