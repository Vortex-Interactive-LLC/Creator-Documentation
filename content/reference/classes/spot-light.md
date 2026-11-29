---
title: SpotLight
description: A conical light emitted from a single point.
---

<!-- 
SpotLight
Revision 1

Written by KingTasaz on August 28th, 2026
-->

## Summary
A `SpotLight` lights the area around its parent. Put it in a [`Part`](./part.md) to light from the part's center, or in an [`Attachment`](./attachment.md) to light from the attachment's position and direction. It shines out of the face set by `Face`.

`Enabled` turns the light on and off. All of its properties can be changed from scripts.

<details>
<summary><b>Properties</b></summary>
Properties of a SpotLight, in the order they appear in Vortex Studio.
<br><br>
<ul>
<details>
<summary><b>Appearance</b></summary>

- [Color](#color): [`Color3`](../datatypes/color3.md)
- [Brightness](#brightness): `Float`
- [Range](#range): `Float`
- [Angle](#angle): `Float`
- [Face](#face): [`Enum.Face`](../datatypes/enumitem.md)

</details>

<details>
<summary><b>Transform</b></summary>

- [Name](#name): `string`

</details>

</ul>
</details>

## Properties

### Angle
> `Float` \
\
The angle of the emission cone. Smaller angles can produce sharper cutoffs, while wider angles create a softer falloff.

<br/>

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


### Face
> [`Enum.Face`](../datatypes/enumitem.md) \
\
Controls the face of the parent [`Part`](./part.md) from which the light is emitted.

<br/>


### Name
> `string` \
\
The name of the `spotlight` and its label in the explorer.

<br/>


### Range
> `Float` \
\
The maximum (linear) range that the light can reach. This controls the brightness falloff over distance but does not increase the brightness.

<br/>
