## Introduction
This page covers the renderer used in Quark.
In short, Quark uses a "Bindless GPU Driven Forward Renderer" written in Vulkan. At a high level this means the renderer:
1. Uses modern features to format data optimally for the GPU
2. Contains the whole scene on the GPU in such a way that many high-performance algorithms become possible
3. Does not store an intermittent `G-Buffer` and instead renders final fragment colors directly to the output

A great overview of what GPU driven rendering is can be found [here](https://vkguide.dev/docs/gpudriven/gpu_driven_engines/). A great overview of Vulkan "best-practices" can be found [here](https://zeux.io/2020/02/27/writing-an-efficient-vulkan-renderer/). These offer much better explanations than I could give here, and have been crucial in helping me implement the current system.

The following sections detail the techniques being used and broadly how these were implemented in Quark.

## Rendering Pipeline

## Simple Material Batching
Quark implements a simple material batching system that is capable of issuing one draw call per material type. The algorithm is simple and follows a couple steps:
- push renderables into large arrays before rendering
- cull renderables
- when building 

- one draw call per material type
- things are formatted into simple arrays
- go through basic algo
- indirect draw calls

Show drawable type
```c++
```

Talk about how its just a memcpy

talk about how draw calls are built

some other minor information about how the commands get re-used for different passes

the commands dont get reset until right before the frame ends to let users do custom things

## Forward Rendering
Oftentimes when rendering, GPUs are not actually limited by the speed at which they can process, but by the speed at which they can get data in. Quark currently uses forward rendering as it reduces the memory bandwidth used compared to deferred rendering. The algorithm being used is not currently forward+, but I plan to implement that in the future.

The primary benefit of using forward rendering is that we don't have to save a G-buffer to the GPU, reducing how much memory bandwidth is used. While we don't have to use a G-buffer, forward renderers typically have much more expensive fragment shaders. To negate this, Quark uses a depth-prepass so pixels are not overdrawn when running fragment shaders. Forward+ would additionally improve performance here, by letting shaders only calculate lighting for lights that are visible.

## Draw Indirect
Draw indirect differs from typical draw calls in that it takes parameters from a GPU buffer instead of the call itself. In Quark this means that the material batching system builds commands directly, then makes one large indirect call to render all of the entities.

The benefit with doing things this way, even naively, is that you get substantial performance improvements. A direct translation of my code to draw indirect was able to immediately achieve a ~2x performance gain.


## Frame Overlapping
The renderer used in Quark uses frame overlapping to better utilize the GPU. If either the CPU or GPU are running faster than one another, we can ease out the work and keep everything saturated by allowing the system to render multiple frames at a time. In the case of Quark, it renders up to 2 frames in parallel.

This system requires

- frame overlapping
- need to support multiple instances of resources
- CPU and GPU might run faster than the other so this smooths things out
- easier to keep the GPU saturated


## Other Minor Methods
Here I mention some other minor methods used to simplify or optimize things.

### Using Transforms Directly
The engine directly uploads transforms to the GPU. By doing things this way the CPU-side of things effectively just becomes a memcpy, and we gain some slight reductions in GPU bandwidth usage.

The actual code is literally just a memcpy:
```c++
```

### Separating Vertex Streams
Vertex streams are separated on for the GPU. The benefit of doing things this way is that we can further reduce memory bandwidth if a shader does not need some specific data.

It lets us optimize things as shown:
- Main color passes use positions, normals, and uvs
- Depth only passes use just the position
- Shadow passes use just the positions

### Unified Vertex Buffers and Texture Arrays
Meshes and textures are internally uploaded to unified buffers containing all of the data. This allows the renderer to only need to bind meshes and textures once, simplifying many processes and opening the door to some GPU algorithms.

Rendering a mesh is then as simple as supplying an offset and length, and getting textures just requires supplying the index.

## Further Optimizations
The renderer is currently in a good state, but it has the ability to be optimized further. The two biggest improvements I could make would be to build command buffers on the GPU and to use forward+ rendering.

Both of these techniques offer significant performance gains, but for now the performance is fast enough. I will likely only implement these features when the need arises so I can focus on more important features in the meantime.

However, in the short term I do need to implement 

## Performance

## Goals:
- Use the GPU efficiently
- Optimize for memory bandwidth
- Simplify the CPU → GPU data pipeline
- Lots of material types
- Support MSAA and transparency natively

## Methods:
- Use indirect draw calls
- One draw call per material type
- Forward+
- Depth pre-pass
- Frustum culling, LOD selection, and occlusion culling possible on GPU
- Aim for minimal processing on the CPU

```c++
// "Drawable" Data

  struct Drawable {
    Transform transform;
    Model model;
  };

// ...

// Command Building Loop

  indirect_commands[_batch_context->total_draw_count + _batch_context->material_draw_count[i]] = {
    .indexCount = mesh_instance->count,
    .instanceCount = 1,
    .firstIndex = mesh_instance->offset,
    .vertexOffset = 0,
    .firstInstance = _batch_context->material_draw_count[i], // material index
  };

  copy_mem(material_data, material, info->material_size);
  copy_mem(transform_data, drawable, sizeof(Drawable));

  material_data += info->material_size;
  transform_data += sizeof(Drawable);
```

- 225k dynamic entities at ~60 fps on a GTX 1070 and Ryzen 1700x
- Indirect draw calls are fast!
- Room to improve

```
---- Performance Statistics ----

Target:  16.67ms (100.00%)
Average: 16.13ms (96.77%)
High:    18.48ms (110.89%)
Low:     16.03ms (96.20%)

// ...

draw_count: 225281
culled_count: 0
```
