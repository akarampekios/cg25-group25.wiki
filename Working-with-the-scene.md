## Overview

* Basic Scene Requirements
* How to control lighting, shading, and reflectivity
* How to pack resources
* How to reset custom parameters
* How to export the scene to GLB
* How to add audio for development
* How to cycle an animation

## Basic Scene requirements

The are a few requirements that `GLTFLoader` (and the engine) expect from the scene. Ensure they are met, or the engine may crash:
* The scene has to define one and only one camera
* The scene has to define one and only one directional light source (Sun)
* The scene must define a skysphere named `__SkySphere__`. For the best results, exclude it from shading (see below). You can disable the sphere in development to be less annoying.

## How to control lighting, shading, and reflectivity

At the moment, all shadows in the scene are ray-traced. In addition to shadows, we use ray-traced reflections, which aren't cheap either. To ensure we only spend resources on what matters, objects, materials, and light sources come with a set of custom properties to control their contribution.

**Material-level Properties**

> Material-level properties will be enabled for all objects sharing the same material

<img width="334" height="139" alt="Screenshot 2025-11-05 004941" src="https://github.com/user-attachments/assets/952a0c6d-0893-47b1-aea0-dfddd82af6d5" />

* `castsShadows` - objects with this material contribute to shadows for compatible light sources (see below)
* `receivesLighting` - objects with this material participate in shading. If turned off, only albedo+alpha is used (useful, for example, for the skysphere or light cones)
* `reflective` - this material should use ray tracing for reflections, or participate in ray tracing for other objects' reflections. If turned off, we will sample from the skysphere for environmental mapping

**Object-level Properties**

> Material-level properties will be enabled only for the selected object.
> IMPORTANT: if animating a composit object, it is safer to mark all child nodes as `animated` too
> IMPORTANT: try animating the deepest node; otherwise, there may be issues with Animator picking up TRS

<img width="329" height="240" alt="Screenshot 2025-11-05 005321" src="https://github.com/user-attachments/assets/4a1a4d07-6ede-4a5f-a77d-4588545daf93" />

* `animated` - this object is animated, and thus requires Buffer/TLAS updates on every frame.
* `castsShadows` - object should contribute to shadows for compatible light sources (see below)
* `receivesLighting` - the object responds to lighting
* `reflective` - this object should use ray tracing for reflections, or participate in ray tracing for other objects' reflections

**Light-level Properties**

<img width="331" height="203" alt="Screenshot 2025-11-05 010225" src="https://github.com/user-attachments/assets/1268d767-e9ab-4ee9-9b88-e5a0c6f3e44a" />

* `animated` - this light (TRS) is animated, and requires an update on every frame.
* `castsShadows` - this light should cast shadows when hitting objects/materials with `castsShadows` enabled

## Export the Scene

**Prepare Animations**

Ensure animations are baked (if you used curves or constraints), go to `Object -> Animation -> Bake Action`.

**Pack Resources**

> This step is not required for the export, but will ensure all external resources are packed into the Blend file for portability.

Go to `File -> External Data -> Pack Resources`:

**Export the Scene**

Go to `File -> Export -> Glb`:

<img width="600" height="auto" alt="export_settings" src="https://github.com/user-attachments/assets/96b012dc-fc83-462c-8541-2fc17274257e" />

## How to add audio for development

> The audio will not be bundled with GLB, but it will help to build animations and scene using the actual soundtrack.

1. Switch to the "Video Squencer" mode
2. Drag and drop the soundtrack, or replace the existing one

## How to cycle an animation

We may need to cycle an animation. For that:
1. Select the object with animation
2. Switch to the "Graph Editor" mode
3. Pick the right channel with the needed property
4. Click "RMK -> Add F-Curve Modifier -> Cycles"