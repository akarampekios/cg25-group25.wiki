## Features

> Animations, geometry, textures, material properties, and custom properties are parsed from the GLB file.

* Ray-Tracing (shadows, reflections) via ray querying API
* PBR
* Animations
* Simple Fog Effect
* Bloom effect
* TODO: maybe rain, water drops, animated "rainy" material application based on surface normal?
* TODO: maybe culling in a compute shader?
* TODO: maybe shadow maps for static objects?

## Setup

> TODO: add more info after polishing

* Main pipeline (RayQueryPipeline)
    * Opaque and transparent render passes
* Post-processing pipeline (Bloom Effect)
    * Bright pass, Vertical and Horizontal blur passes, composite pass

## Optimizations

* Indirect drawing
* Sphere-based, epsilon-based camera frustrum culling (on CPU for now)
* Limited TLAS and Buffer updates (only for animated objects)
* Ray queries only for objects that are configured to contribute to visuals