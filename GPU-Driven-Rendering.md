## Introduction
This page covers the renderer used in Quark.
In short, Quark uses a "Bindless GPU Driven Forward Renderer" written in Vulkan. At a high level, this means the renderer:
1. Uses modern features to format data optimally for the GPU
2. Contains the whole scene on the GPU in such a way that many high-performance algorithms become possible
3. Does not store an intermittent `G-Buffer` and instead renders final fragment colors directly to the output

A great overview of what GPU-driven rendering is can be found [here](https://vkguide.dev/docs/gpudriven/gpu_driven_engines/). A great overview of Vulkan "best practices" can be found [here](https://zeux.io/2020/02/27/writing-an-efficient-vulkan-renderer/). These offer much better explanations than I could give, and have been crucial in helping me implement the current system.

**Note:** Most of my time has gone into developing a solid foundation for the renderer. The shaders being used are currently as barebones as it gets, but there is nothing stopping the system from using something higher-fidelity. I just haven't developed that yet because my focus has been elsewhere.

## Frame Breakdown
[[/images/Frame-Color.PNG|Frame color]]

I am going to break down what happens during a frame in the demo.

### 

Here is what it looks like as seen in RenderDoc:

[[/images/Frame-Breakdown.PNG|Frame breakdown as seen in RenderDoc]]

Explained at each step:

- At `0 - 10` the renderer waits for the last frame to finish, unmaps some buffers, and begins recording commands for the next frame.

- At `11 - 995` we draw the depth pre-pass and at `18 - 993` is where we draw everything with a `ColorMaterial`. Internally this step binds the vertex and index buffers, binds the rendering pipeline, binds the resources to the shaders, pushes constants, and finally issues an indirect draw call.

- At `996 - 1988` we draw the color pass and issue the indirect draw call at `1002-1977` for everything with a `ColorMaterial`. Like before, this step does everything from binding vertex buffers to pushing constants.

- At `1981` we draw the UI. Since this scene has no UI being rendered the draw count is 0.

- At `1985` we resolve for MSAA. Since the engine uses a forward renderer, we natively have support for MSAA and manually resolve it here. Manually resolving MSAA here doesn't affect performance any, but was simpler to implement in this instance.

- At `1988` we blit the image to the swap chain. The renderer uses `RGBA16` colors to support HDR rendering, so we need to blit from this image to the swap chain for displaying.

- At `1990` we have finished recording commands and can submit to the GPU.

### Depth Prepass
[[/images/Frame-Depth.png|Frame depth]]
The renderer uses a depth pre-pass. This is so that we can negate the effects of pixel overdraw for expensive fragment shaders. In this case, the depth pre-pass is not particularly needed (and is probably slower), but we're already rendering at 1,000 FPS so it doesn't really matter.

Finally, the renderer uses reverse-z for depth. This means that depth values are mapped in reverse from 1.0 to 0.0, improving floating point precision over larger ranges. More information can be found [here](https://developer.nvidia.com/content/depth-precision-visualized).

### UI Rendering
At the moment, the CPU builds triangle lists that then get pushed to the GPU for rendering. This approach was inspired by the approach outlined in [One Draw Call UI](https://www.gamedeveloper.com/disciplines/one-draw-call-ui). The benefit of this approach is that rendering UI, and specifically text, is incredibly simple and supports transparency without any tricks.

[[/images/Text.PNG|Text Rendering]]

To get better text edges the engine uses MSAA when rendering UI. A better approach in the future would be to use signed distance fields, but some more work would be required to get it integrated nicely. For now, this approach works well enough for my needs.

## Material Batching with Indirect Rendering
Quark implements a simple material batching system that is capable of issuing one draw call per material type using indirect rendering.

The algorithm follows a few simple steps:
1. Push drawables into batches at runtime
2. Process all drawables, performing some basic culling or other processing
3. Copy over surviving drawables with their material info to the GPU.
4. Build indirect commands from surviving drawables
5. Issue indirect commands for required render passes
6. Clear batches for the next frame

All a user has to interface with is a single function call. This function looks like this:
```c++
inline void push_drawable(u32 material_id, Drawable* drawable, void* material_data);
```
It takes a material ID, a pointer to drawable data to copy, and a pointer to material data to copy. This function copies the passed-in data onto the end of the current batch for the material ID.

Drawables are also simple, consisting of a `Transform` and `Model`.
```c++
struct Drawable {
  Transform transform;
  Model model;
};
```
These effectively get `memcpy`'d over to the GPU.

Copying these over and building draw commands looks like this:
```c++
indirect_commands[batches->total_draw_count + batches->material_draw_counts[i]] = {
  .indexCount = mesh->count,
  .instanceCount = 1,
  .firstIndex = mesh->offset,
  .vertexOffset = 0,
  .firstInstance = batches->material_draw_counts[i], // material index
};

copy_mem(material_data, material, material_info->material_size);
copy_mem(drawable_data, drawable, sizeof(Drawable));

material_data += material_info->material_size;
drawable_data += sizeof(Drawable);
```
Commands get built into one large buffer with offsets for each batch. The important part to note is just how simple it is to build commands and push data. Virtually zero processing is done, keeping the system extremely fast.

Commands are also re-used for separate render passes and are not cleared until as late as possible. We do the former so that we can re-use commands from the depth pre-pass for the main color pass. We do the latter so that if a user wanted to use the commands for something custom, they can do that.

## Forward Rendering
Quark uses forward rendering for a couple of reasons: less memory bandwidth usage, native MSAA, and native transparency. Compared to deferred rendering, antialiasing and transparency require fewer tricks, and the memory bandwidth reductions are extremely helpful for scaling with high resolutions better.

Since the renderer is not deferred and does not use a G-buffer, it performs a depth pre-pass to negate overdraw for the more expensive fragment shaders. The algorithm being used currently is not forward+, but I plan to implement that in the future. Forward+ would be useful to bring the number of lights supported on par or beyond that of deferred rendering. Having MSAA and transparency natively is also a huge win since we get real antialiasing and real transparency without tricks.

## High-Level Optimizations

### Draw Indirect
Draw indirect differs from typical draw calls in that it takes parameters from a GPU buffer instead of the call itself. In Quark this means that the material batching system builds commands directly, then makes one large indirect call to render all of the entities.

The benefit of doing things this way, even naively, is that you get substantial performance improvements. A direct translation of my code to use draw indirect immediately achieved a ~2x performance gain.

### Frame Overlapping
The renderer used in Quark uses frame overlapping to better utilize the GPU. This helps to ease things out and keep systems saturated if the CPU or GPU aren't running at the same speed (which is virtually always). In the case of Quark, it renders up to 2 frames in parallel.

This adds some complexity and requires all resources to have multiple copies if they are going to be read/write. Many APIs in the renderer have been written with this fact in mind, and support creating multiple resources from the same info struct.

### Uploading Transforms Directly
The engine directly uploads transforms to the GPU. By doing this, the CPU-side of things effectively just becomes a memcpy as seen in the material batching system. It removes the need to calculate per-object transformation matrices while also letting us upload only 12 floats for this.

An example of what this looks like was shown in [Material Batching with Indirect Rendering](#material-batching-with-indirect-rendering).

### Separating Vertex Streams
Vertex streams are separated into separate buffers of positions, normals, and uvs. The benefit of this approach is that if a shader doesn't need normals or uvs, it isn't required to read those in. This is particularly the case with the depth pre-pass since it only needs the positions.

### Unifying Vertex Buffers and Texture Arrays
Meshes and textures are internally uploaded to unified buffers. This allows the renderer to only bind meshes and textures once, simplifying many processes and opening the door to some GPU-based algorithms.

Rendering a mesh just requires specifying an offset and length into the buffer, and rendering textures just requires supplying the index into the array.

## Further Optimizations
The renderer is currently in a good state, but it has the ability to be optimized further. The two biggest improvements I could make would be to build command buffers on the GPU and to use forward+ rendering. Both of these techniques offer significant performance gains but would require significant engineering work for performance that isn't needed yet.

One easy change for free performance would be to use SIMD for culling.

## Additions
The renderer currently does not have a way to perform post-process passes. This will get added eventually as they can make some really unique effects.

## Performance
In a quick performance benchmark I made, I was able to get 225k draw calls while rendering textured entities on a GTX 1070 and Ryzen 7 1700x. This is largely a contrived benchmark, but it helps to show that performance will be good enough for many types of games.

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