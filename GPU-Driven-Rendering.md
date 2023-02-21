## Introduction

## Frame Overlap

## Separating Vertex Streams

## Texture Arrays

## Material Batching

## Transforms and Models

## Further Optimizations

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
