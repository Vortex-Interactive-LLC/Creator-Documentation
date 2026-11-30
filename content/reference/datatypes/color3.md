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

workspace.Part.Color = orange
```

## Constructors

- `Color3.new(r: number?, g: number?, b: number?): Color3` - returns a color from components from `0` to `1`. Missing components are `0`;
- `Color3.fromRGB(r: number?, g: number?, b: number?): Color3` - returns a color from components from `0` to `255`. Missing components are `0`.

## Properties

- `R`, `G`, `B` - `number`, the red, green, and blue components from `0` to `1`.

## Methods

- `Lerp(goal: Color3, alpha: number): Color3` - returns the color `alpha` of the way to `goal`, blending each component.

## Operators

- `Color3 == Color3` - returns whether every component is equal.
