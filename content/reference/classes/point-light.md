---
title: PointLight
description: A spherical light emitted from a single point.
---

<!-- 
PointLight
Revision 1

Written by KingTasaz on August 28th, 2026
-->

## Summary
A `PointLight` lights the area around its parent. Put it in a [`Part`](./part.md) to light from the part's center, or in an [`Attachment`](./attachment.md) to light from the attachment's position and direction.

`Enabled` turns the light on and off. All of its properties can be changed from scripts.

<details>
<summary><b>Properties</b></summary>
Properties of a Pointlight, in the order they appear in Vortex Studio.
<br><br>
<ul>
<details>
<summary><b>Appearance</b></summary>

- [Color](#color): [`Color3`](../datatypes/color3.md)
- [Brightness](#brightness): `Float`
- [Range](#range): `Float`

</details>

<details>
<summary><b>Transform</b></summary>

- [Name](#name): `string`

</details>

</ul>
</details>

## Properties

### Brightness
> `Float` \
\
The emission brightness of the light. It does not affect the range.

<br/>

### Color
> [`Color3`](../datatypes/color3.md) \
\
Determines the color of the emitted light. Darker colors have the same effect as turning off the light.

<br/>


### Name
> `string` \
\
The name of the `Pointlight` and its label in the explorer.

<br/>


### Range
> `Float` \
\
The maximum spherical range of the light. This controls the brightness falloff over distance but does not increase the brightness.

<br/>
