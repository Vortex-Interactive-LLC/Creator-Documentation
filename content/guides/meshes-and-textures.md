---
title: Meshes & Textures
description: Upload models and images, then use them in Studio.
---
Custom models and images are uploaded as assets. Each upload gets a numeric asset id, which you use in Studio or in a script. A script can create a [`MeshPart`](../reference/classes/mesh-part.md) and set its `MeshId` to an uploaded model. A [`SurfaceAppearance`](../reference/classes/surface-appearance.md) inside a mesh part replaces its texture.

## Uploading a model

Upload models on [Vortex Create](https://create.playvortex.io/models).

- File types: `.glb`, `.obj`, and `.fbx`;
- At most 20 MB and 20,000 triangles;
- Static models only. Animated or rigged models are rejected;
- A `.glb` must be a single self-contained file, with its textures embedded and no external files or extensions.

A `.obj` model can be uploaded together with its `.mtl` file and texture images. If a model needs a texture that is not included, the upload asks for it. Textures are limited to 5 MB and are shrunk to fit 2048 x 2048. You can use uploads in Studio straight away. They are reviewed as soon as you upload them, and don't load in games until they're approved.

## Uploading an image

Upload images on [Vortex Create](https://create.playvortex.io/images) as well.

- PNG, JPG, or WEBP files, but not animated ones;
- At most 5 MB, converted to PNG and shrunk to fit 2048 x 2048;
- Up to 500 images per account.

Each account can have up to 200 models. Models, images, and sounds share 512 MB of storage per account. Uploads are private to you until you share them. See [Asset Privacy](./asset-privacy.md).

## Using a model in Studio

Add a `MeshPart`, select it, and set `MeshId` in the Model section of the Properties panel to the asset id. Studio checks that the asset exists, is a model, and that you can use it, then resizes the part to the model's proportions. If the id is wrong or belongs to an image, Studio shows an error instead.

`CollisionFidelity` chooses the collision shape: `Default`, `Hull`, `Box`, `PreciseConvexDecomposition`, or `Tunable`.

## Using an image

Images go anywhere a GUI takes an image. Set `ImageLabel.Image` to the asset id. See [Building GUIs](./gui.md).

```luau
imageLabel.Image = 1234567
```

## Textures on parts

A `Decal` draws an image on one face of a part, and a `Texture` tiles an image over a face. Set their `Texture` property to an image asset id, and `Face` to pick the side. See [`Decal`](../reference/classes/decal.md) and [`Texture`](../reference/classes/texture.md).
