---
title: Part
description: A basic physical shape in the world.
---
<!-- 
Part
Revision 2
Written by KingTasaz on August 28th, 2026
-->

## Summary

A `Part` is a block, ball, cylinder, wedge, or corner wedge that is drawn and simulated in the `Workspace`. The properties, methods, and signals on this page are shared by every part class, including [`MeshPart`](./mesh-part.md), [`Seat`](./seat.md), and [`SpawnLocation`](./spawnlocation.md).

```luau
local part = Instance.new("Part")
part.Size = Vector3.new(4, 1, 4)
part.Position = Vector3.new(0, 10, 0)
part.Color = Color3.fromRGB(255, 0, 0)
part.Anchored = false
part.Parent = workspace
```

## Properties

### Appearance

- `Color` - [`Color3`](../datatypes/color3.md), the color of the part. Defaults to `163, 162, 165` in RGB;
- `BrickColor` - [`BrickColor`](../datatypes/brick-color.md), the color of the part as the nearest named color. Setting it sets `Color`. It is not saved or sent to other players, only `Color` is;
- `Transparency` - `number` from `0` to `1`, where `0` is opaque and `1` is invisible. Defaults to `0`;
- `LocalTransparencyModifier` - `number` from `0` to `1`, extra transparency applied only on the client that sets it. It is not replicated. Defaults to `0`;
- `Material` - [`Enum.Material`](../globals/enum.md#material), the surface the part is drawn with. It also sets the part's friction and elasticity unless `CustomPhysicalProperties` is set. Defaults to `Smooth`;
- `CollisionGroup` - `string`, the name of the [collision group](./physics-service.md) the part belongs to. Parts collide only with parts whose groups collide with theirs. A name that is not registered counts as `Default`. Defaults to `Default`;
- `CustomPhysicalProperties` - [`PhysicalProperties?`](../datatypes/physical-properties.md), the friction and elasticity this part uses instead of its material's. `nil` uses the material's. When two parts touch, each value is the average of the two parts' values, weighted by their `FrictionWeight` and `ElasticityWeight`. Characters ignore the weights and take the lower friction;
- `CastShadow` - `boolean`, whether the part casts a shadow. Defaults to `true`;
- `TopSurface`, `BottomSurface`, `FrontSurface`, `BackSurface`, `LeftSurface`, `RightSurface` - [`Enum.SurfaceType`](../globals/enum.md#surfacetype), the look of each face: `Smooth`, `Studs`, or `Inlet`. Each defaults to `Smooth`;

### Shape and transform

- `Shape` - [`Enum.PartType`](../globals/enum.md#parttype), one of `Block`, `Ball`, `Cylinder`, `Wedge`, or `CornerWedge`. Defaults to `Block`;
- `Size` - [`Vector3`](../datatypes/vector3.md), the size of the part in studs. Defaults to `4, 1, 2`;
- `Position` - [`Vector3`](../datatypes/vector3.md), the position of the part's center in world space;
- `CFrame` - [`CFrame`](../datatypes/cframe.md), the position and rotation of the part;
- `Orientation` - [`Vector3`](../datatypes/vector3.md), the rotation of the part in degrees, applied in Y, X, Z order;
- `Rotation` - [`Vector3`](../datatypes/vector3.md), the rotation of the part in degrees, applied in X, Y, Z order;
- `PivotOffset` - [`CFrame`](../datatypes/cframe.md), the offset of the pivot from `CFrame`, used by `GetPivot` and `PivotTo`. Defaults to the identity `CFrame`;

### Behavior

- `Anchored` - `boolean`, when `true` the part does not move from physics. Defaults to `true`;
- `CanCollide` - `boolean`, whether other parts and characters collide with the part. Defaults to `true`;
- `CanTouch` - `boolean`, whether `Touched` and `TouchEnded` fire for the part. Defaults to `true`;
- `CanQuery` - `boolean`, whether a part with `CanCollide` set to `false` is hit by `Raycast`, `Mouse.Hit`, `Mouse.Target`, and `ClickDetector` hover. Parts with `CanCollide` set to `true` are always hit. `Spherecast` and `Blockcast` never hit parts with `CanCollide` set to `false`. Defaults to `true`;
- `Truss` - `boolean`, whether characters can climb the part. Defaults to `false`;
- `Locked` - `boolean`, whether the part can be selected by clicking it in Vortex Studio. Defaults to `false`;

### Physics

- `AssemblyLinearVelocity` - [`Vector3`](../datatypes/vector3.md), the velocity of the part's assembly in studs per second;
- `AssemblyAngularVelocity` - [`Vector3`](../datatypes/vector3.md), the rotational velocity of the part's assembly in radians per second;
- `Velocity` - [`Vector3`](../datatypes/vector3.md), the same value as `AssemblyLinearVelocity`;
- `AngularVelocity`, `RotVelocity` - [`Vector3`](../datatypes/vector3.md), the same value as `AssemblyAngularVelocity`;
- `Mass` - `number`, read-only, the mass of the part, from its shape and `Size`;
- `CenterOfMass` - [`Vector3`](../datatypes/vector3.md), read-only, the center of mass relative to the part's position;
- `Massless` - `boolean`, when `true` the part adds no mass to its assembly unless it is the assembly's root. Defaults to `false`;
- `RootPriority` - `number` from `-127` to `127`, the part with the highest value becomes the root of its assembly. Defaults to `0`;
- `AssemblyRootPart` - `Part`, read-only, the root part of the part's assembly. Parts joined by a [`WeldConstraint`](./weld-constraint.md) or [`Weld`](./weld.md) share one assembly;
- `AssemblyMass` - `number`, read-only, the total mass of the assembly. Infinite for an anchored assembly;
- `AssemblyCenterOfMass` - [`Vector3`](../datatypes/vector3.md), read-only, the center of mass of the assembly in world space;
- `Name`, `ClassName`, `Parent`.

## Methods

- `GetRootPart(): Part` - returns the root part of the assembly, the same as `AssemblyRootPart`;
- `GetConnectedParts(recursive: boolean?): { Part }` - returns the parts joined to this part. When `recursive` is `true`, also returns the parts joined to those;
- `GetJoints(): { Instance }` - returns the welds that join the part to other parts;
- `GetPivot(): CFrame` - returns `CFrame` multiplied by `PivotOffset`;
- `PivotTo(target: CFrame)` - moves the part so its pivot is at `target`;
- `ApplyImpulse(impulse: Vector3)` - changes the velocity of the part's assembly by `impulse` divided by the assembly's mass. Does nothing to anchored assemblies;
- `ApplyAngularImpulse(impulse: Vector3)` - changes the spin of the part's assembly by `impulse` divided by its rotational inertia. Does nothing to anchored assemblies;
- `ApplyImpulseAtPosition(impulse: Vector3, position: Vector3)` - like `ApplyImpulse`, and also spins the assembly when `position` is off its center of mass. `position` is a world position;
- `SetNetworkOwner(player: Player?)` - sets which player simulates the part's assembly, or the server when `nil`. Server only; errors on anchored assemblies;
- `GetNetworkOwner(): Player?` - returns the player that simulates the part's assembly, or `nil` for the server. Server only; errors on anchored assemblies;
- every method of an [`Instance`](./instance.md).

## Signals

- `Touched(otherPart: Part)` - fires when another part with `CanTouch` set to `true` starts touching this part;
- `TouchEnded(otherPart: Part)` - fires when that contact ends;
- every signal of an [`Instance`](./instance.md).

## Notes

- Connecting to `Touched` or `TouchEnded` raises an error while `CanTouch` is `false`.
