---
title: PhysicalProperties
description: How heavy, slippery, and bouncy a part is.
---

## Summary

A `PhysicalProperties` holds the density, friction, and elasticity of a part. Every [`Material`](./enum.md) has its own values.

```luau
local ice = PhysicalProperties.new(Enum.Material.Ice)
print(ice.Friction) --> 0.02

local bouncy = PhysicalProperties.new(0.7, 0.3, 0.9)
print(bouncy.Elasticity) --> 0.9
```

## Constructors

- `PhysicalProperties.new(material: EnumItem): PhysicalProperties` - returns the values of that material;
- `PhysicalProperties.new(density: number, friction: number, elasticity: number, frictionWeight: number?, elasticityWeight: number?): PhysicalProperties` - returns the values you give. The weights default to `1`. Values outside the ranges below are moved to the nearest limit. Raises an error if a value is not a finite number.

## Properties

- `Density` - `number` from `0.01` to `100`, how heavy the part is for its size. A part's mass is its volume times its density;
- `Friction` - `number` from `0` to `2`, how much the part grips. Low values are slippery;
- `Elasticity` - `number` from `0` to `1`, how much the part bounces;
- `FrictionWeight` - `number` from `0` to `100`, how much this part's friction counts when it touches another part;
- `ElasticityWeight` - `number` from `0` to `100`, how much this part's elasticity counts when it touches another part.

## Operators

- `PhysicalProperties == PhysicalProperties` - returns whether every value is equal.
