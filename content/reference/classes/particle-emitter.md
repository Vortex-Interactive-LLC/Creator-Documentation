---
title: ParticleEmitter
description: Emits particles from a part or attachment.
---

## Summary

A `ParticleEmitter` spawns small camera-facing sprites from the part or [`Attachment`](./attachment.md) it is parented to.

```luau
local emitter = Instance.new("ParticleEmitter")
emitter.Rate = 40
emitter.Lifetime = NumberRange.new(1, 2)
emitter.Speed = NumberRange.new(6, 10)
emitter.SpreadAngle = Vector2.new(20, 20)
emitter.Size = NumberSequence.new(1, 0)
emitter.Color = ColorSequence.new(Color3.new(1, 0.6, 0.1), Color3.new(1, 0, 0))
emitter.Parent = workspace.Part
```

## Properties

- `Enabled` - `boolean`, whether new particles are emitted. Defaults to `true`;
- `Rate` - `number` from `0` to `10000`, the particles emitted per second. Defaults to `20`;
- `Lifetime` - [`NumberRange`](../datatypes/number-range.md) from `0` to `600`, how many seconds a particle lives. Defaults to `5, 10`;
- `Speed` - [`NumberRange`](../datatypes/number-range.md) from `-10000` to `10000`, the starting speed in studs per second. Defaults to `5, 5`;
- `SpreadAngle` - [`Vector2`](../datatypes/vector2.md) from `0` to `180` on each axis, the cone angle in degrees. Defaults to `0, 0`;
- `Acceleration` - [`Vector3`](../datatypes/vector3.md) from `-10000` to `10000` on each axis, a constant acceleration in studs per second squared. Defaults to `0, 0, 0`;
- `Drag` - `number` from `0` to `1000`, how quickly particles slow down. Defaults to `0`;
- `WindAffectsDrag` - `boolean`, when `true` and `Drag` is above `0`, particles drift with [`Workspace.GlobalWind`](./workspace.md). Defaults to `false`;
- `Rotation` - [`NumberRange`](../datatypes/number-range.md) from `-10000` to `10000`, the starting rotation in degrees. Defaults to `0, 0`;
- `RotSpeed` - [`NumberRange`](../datatypes/number-range.md) from `-10000` to `10000`, the rotation speed in degrees per second. Defaults to `0, 0`;
- `Size` - [`NumberSequence`](../datatypes/number-sequence.md) with values from `0` to `1000`, the size in studs over the particle's life. Defaults to `1`;
- `Squash` - [`NumberSequence`](../datatypes/number-sequence.md) with values from `-3` to `3`, the stretch over the particle's life. Positive values make particles taller and thinner, and negative values make them wider and flatter. Defaults to `0`;
- `Transparency` - [`NumberSequence`](../datatypes/number-sequence.md) with values from `0` to `1`, the transparency over the particle's life. Defaults to `0`;
- `Color` - [`ColorSequence`](../datatypes/color-sequence.md), the color over the particle's life. Defaults to white;
- `Texture` - `number`, the asset id of an [uploaded image](../../guides/meshes-and-textures.md). `0` draws a built-in sparkle. Defaults to `0`;
- `LightEmission` - `number` from `0` to `1`, how much the color is added to what is behind it instead of covering it. Defaults to `0`;
- `LightInfluence` - `number` from `0` to `1`, how much the scene's lighting darkens or brightens particles. At `0`, particles ignore lighting. Defaults to `1`;
- `Brightness` - `number` from `0` to `1000`, multiplied with the color. Defaults to `1`;
- `Orientation` - [`Enum.ParticleOrientation`](../globals/enum.md), how particles are turned. Defaults to `FacingCamera`;
- `ZOffset` - `number` from `-1000` to `1000`, how far in studs particles are drawn toward the camera. Defaults to `0`;
- `LockedToPart` - `boolean`, whether live particles move with the part. Defaults to `false`;
- `EmissionDirection` - [`Enum.NormalId`](../globals/enum.md), the face particles leave from. Defaults to `Top`;
- `Shape` - [`Enum.ParticleEmitterShape`](../globals/enum.md), the shape particles are emitted from. Defaults to `Box`;
- `ShapeStyle` - [`Enum.ParticleEmitterShapeStyle`](../globals/enum.md), whether particles start inside the shape or on its surface. Defaults to `Volume`;
- `ShapeInOut` - [`Enum.ParticleEmitterShapeInOut`](../globals/enum.md), whether particles move out of or into the shape. Defaults to `Outward`;
- `ShapePartial` - `number` from `0` to `1`. It is saved but has no effect. Defaults to `1`;
- `VelocityInheritance` - `number` from `0` to `1`, how much of the part's velocity particles inherit. Defaults to `0`;
- `TimeScale` - `number` from `0` to `100`, the speed of the simulation. Defaults to `1`;
- `FlipbookLayout` - [`Enum.ParticleFlipbookLayout`](../globals/enum.md), the grid of frames in `Texture`. Defaults to `None`;
- `FlipbookMode` - [`Enum.ParticleFlipbookMode`](../globals/enum.md), how the frames play. Defaults to `Loop`;
- `FlipbookFramerate` - [`NumberRange`](../datatypes/number-range.md) from `0` to `120`, the frames per second. Defaults to `1, 1`;
- `FlipbookStartRandom` - `boolean`, whether each particle starts on a random frame. Defaults to `false`;
- `Name`, `ClassName`, `Parent`.

## Methods

- `Emit(count: number?)` - emits `count` particles at once. `count` defaults to `1` and is at most `1000`;
- `Clear()` - removes every live particle.

## Notes

- The emitter must be parented to a part or an `Attachment` to show;
- Particles are drawn on each client and do not collide.
