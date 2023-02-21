This section explains a number of features and technologies that I have implemented for the engine.

# Bindless GPU Driven Forward Renderer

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

# Entity Component System
Quark utilizes a custom entity component system based on bitsets. The project previously used [EnTT](https://github.com/skypjack/entt), but after wrangling with some systems that felt bloated to use, I decided I would roll my own.

Like previously mentioned, the entity component system is based on a bitset. This allows us to accelerate many algorithms using CPU intrinsics while also allowing us to reduce the memory footprint of component flags considerably. It also features stable component pointers, which is useful for libraries like Bullet3 that interally hold on to object pointers.

## Algorithm
The algorithm is straightforward and only consists of a few parts. I was able to implement it in one day. By the next day, I was able to implement a serialization mechanism on top of it.

The key parts of the algorithm include the following:
- Use an incrementing integer id for each component type
- Store component flags in bitsets
- Store component data in contiguous arrays
- Store flags for empty locations
- Compose component archetypes using logical `AND`
- Branchlessly iterate through archetypes using `CLZ`

Each component should have an incrementing integer id for referencing it. This allows component ids to map directly to their component table, making indexing very simple.

Components flags are stored in bitsets. Bitsets are very efficient data structures for storing large numbers of booleans. Bitsets also have the advantage of being able to utilize CPU instructions for common operations. In the case of my engine, this allows archetypes to be composed in batches of 32 entities at a time.

Component data is stored in contiguous arrays. Since each bit in the bitset corresponds to one entity in the entity component system, the bitsets map 1-1 with the component tables. This makes indexing as simple as getting the group offset and adding it to the bit offset.

By storing empty locations in a bitset, we can speed up the algorithm that finds new empty locations. Since this is stored as a bitset, we know there is an empty location when the current `u32` group is not equal to `0xffffffff`. Effectively, when there is no storage, all bits are set, and when there is storage, at least one bit is not set. Further improvements could be made by using a hierarchical bitset, but the current implementation is already fast enough.

Since the ECS is using a bitset, archetypes are composed in batches of 32. The algorithm for this looks like this:
```c++
// Filter for non-empty locations
u32 archetype = ~ctx->ecs_bool_table[ctx->ecs_empty_flag][i];

// Filter for active entities
archetype &= ctx->ecs_bool_table[ctx->ecs_active_flag][i];

// Filter for includes
for(u32 j = 0; j < includes_count; j += 1) {
  archetype &= ctx->ecs_bool_table[include_ids[j]][i];
}

// Filter for excludes
for(u32 j = 0; j < excludes_count; j += 1) {
  archetype &= ~ctx->ecs_bool_table[exclude_ids[j]][i];
}
```
First, we grab all non-empty positions and filter for active entities. Then, we filter using logical `AND` for components we want to include and components we want to exclude. It is important to note that we logically `NOT` the filter for excludes and empty locations to get everything **without** those bits set.

Once we have the group of entities that have the right combination of components, we can iterate through them like so:
```c++
while(archetype != 0) {
  u32 local_index = __builtin_ctz(archetype); // get the index of the last 1
  archetype ^= 1 << local_index; // remove the 1 from our copy
  // apply user function ...
}
```
This utilizes GCC/Clang's `__builtin_ctz()` method to find the index of the last 1 bit in the group. Once we calculate the index, we can zero the bit, then apply the update function to the entity. Once we have no more entities that match the group, the archetype will equal zero, and we can continue to the next group.

## Performance
The rendering benchmark is able to process 225k entities in ~3.5ms on my machine (Ryzen 7 1700x). The algorithm is already ~3.5x faster than it used to be after some simple optimizations, and I expect it still has room to grow. If extra performance is needed, further optimizations could be made using SIMD to process entities in even larger batches. For now it's fast enough, so further improvements likely wont be needed soon.

The following is a frame-time breakdown of the rendering benchmark on my machine (Ryzen 7 1700x and GTX 1070). The notable function here is `update0` which processes all renderable entities and sets them up to render.
```
---- Job Runtimes ----
update_window_inputs           |   0.13 ms |   0.79%
update_all_actions             |   0.00 ms |   0.02%
update_tag                     |   0.00 ms |   0.00%
update0                        |   3.53 ms |  21.67%
update_cameras                 |   0.00 ms |   0.03%
begin_frame                    |   0.04 ms |   0.24%
begin_drawing_materials        |   0.02 ms |   0.14%
draw_material_batches          |  12.05 ms |  73.90%
reset_material_batches         |   0.00 ms |   0.00%
end_drawing_materials          |   0.01 ms |   0.06%
end_frame                      |   0.51 ms |   3.14%
```

## Plans
- Lazily allocate component tables

# Plugins / Modding
- dynamic libraries
- create apis that make modding easy
- dllimport and dllexport on windows (engine_api, engine_var)

## Interfacing

# Game State Snapshots
The game state snapshot system used in Quark works by dumping the entity component system and global resources out to disk. The system is simple and fast, and is also capable of automatically adapting to changes in data. It is not intended to replace a dedicated save system; rather, it acts as a really fast quick-save system.

The current implementation is as simple as it gets but requires a handful of things to remain constant between loads and saves. During gameplay, this is not a concern since changes that would break the system only happen during initialization. Component IDs, global resources, and asset IDs all don't change at runtime so the system can be used to quickly reload the game state.

## Algorithm Explanation
Currently, the algorithm follows a couple steps:
- Write entity component system to memory
- Write global resources to memory
  - Store in special ".static" section
  - Find “.static” sections at runtime
- Compress
- Write out to disk

Section attributes are used to declare custom data segments in a binary. In Quark, serializable resources are put in a custom ".static" section. We can then with some operating system magic get a pointer to the actual data of this section at runtime. Since we now have the pointer, it's as simple as reading and writing to the pointer to save and load the data.

The engine uses [LZ4](https://github.com/lz4/lz4) since it decompresses extremely fast while giving good results. A lot of the data in the final snapshot is typically empty, so it's common to see the file size go from `33MB` down to `1.2MB` for example.

## API Example
```c++
void save_snapshot(const char* filename);
void load_snapshot(const char* filename);
```
Saving and loading the snapshot is as simple as calling `save_snapshot()` or `load_snapshot()`.

## Long-Term Saves
While the snapshot system technically works across multiple runs of a program it's not stable and will break long-term. An actual save system could account for that by implementing some 
However, the snapshot system was built to be super fast and doesn't plan on taking any of this into account
, need to implement some
To support actual game saves I would need to implement

- Improve robustness over long-term changes
- Support custom hooks
The current implementation isn't particularly robust to long-term changes. It would be nice to use it for long-term level-editing, but that's not quite possible yet. I just need to update the schema to support changes to components, plugins, and assets breaking.

The system should support custom preprocessing hooks. This could be used to embed new data, update current data, and support pointers. More thinking needs to be done.

# Generic Input Actions
- Treat all actions as 0 to 1
- bind multiple inputs to an action
- support keyboard, mouse, and joystick inputs all in one place

# Job Scheduler
- Create a list of jobs to run in the engine. global init, global deinit, init, deinit, update
- Handle changes between sets of job lists
- Gather some performance statistics

# GLSL Language Extension / Transpiler
For this project, I built a GLSL language extension/transpiler with the ability to include other files and put related shaders in the same file. I built it using a python script to convert engine shaders to separate `.vert` and `.frag` files. It then takes these files and compiles them to spirv, in parallel, using `glslangValidator`.

## Explanation
```glsl
// INCLUDE: DEFAULT
// SHADER_TYPE: DEFAULT
// PUSH_CONSTANT: CUSTOM
// WORLD_DATA: SIMPLE
```
At the top of every shader file, we state other files that we want to include. These files by default live in their respective `quark_engine/shaders/[INCLUDE_NAME]` folder. For example, an `ls` in `/shaders/include` gives:
```
default.glsl simple.glsl
```
And at any point, if I want to include one of these files I can write:
```
// INCLUDE: [FILENAME]
```
Which must go at the top of the file.

By default `// INCLUDE: DEFAULT` will grab `/shaders/include/default.glsl` and will paste that file under the include definition.

The way I break up includes will probably change in the future, but I made sure that was easy to do. The system allows you to configure which folders to pull from by changing a single variable.

```glsl
// normal glsl code defining shader inputs ...

// SECTION: VERTEX

void main() {
  // grab index ...
  // grab position, rotation, scale using index ...

  // do some world-space calculations
  WORLD_POSITION = rotate(VERTEX_POSITION * scale, rotation) + position;
  WORLD_NORMAL = rotate(VERTEX_NORMAL, rotation);
  WORLD_UV = VERTEX_UV;

  // calculate the screen-space position
  POSITION = MAIN_VP * vec4(WORLD_POSITION, 1.0f);
}

// SECTION: FRAGMENT

// fragment shader code ...
```

The area between the `// SECTION: VERTEX` and `// SECTION: FRAGMENT` attributes define the vertex shader. All of the code in this section will only be copied over to the vertex shader. Code before this section is copied over to both shaders.

The vertex shader also uses an included `rotate()` function. It rotates a vec3 by a quaternion using [this implementation](https://blog.molecular-matters.com/2013/05/24/a-faster-quaternion-vector-multiplication/).

The rest of the file looks like this:
```glsl
// vertex shader code ...

// SECTION: FRAGMENT

void main() {
  // Uses included aces() tone mapping function
  COLOR = aces(instances[INDEX].color);
}
```
The fragment section starts at `// SECTION: FRAGMENT` and ends at the end of the file.

The aces tone mapping function used was included from another file, and was translated to GLSL using [this implementation](https://github.com/TheRealMJP/BakingLab/blob/master/BakingLab/ACES.hlsl).

## Plans
- Consolidate includes a bit better

# CLI Tooling
The engine uses a python script to simplify the building and package process for games. This means that a user will almost never have to wrangle with C++ build systems.

The script offers a simple API for doing common tasks like:
- Building
- Running
- Managing plugins

## Examples
Here is an example of the script where it prints out help information:
```
...\Quark>quark build
Build Help:
  Options:
    debug        - Debug build
    release      - Release build
    init         - Initialize build files
    help         - Build help
```

Here is another example that uses shorthands to compile a debug build:
```
...\Quark> quark b d
- Cleaning previous build
-- Building plugin: spaceships
...
- Building debug build
- Finished building debug build
...
- Cleaning old build
- Copying debug build
...
- Finished copying debug build
```
The script copies everything into a `build/current` folder which houses the most recent build.

The script is built so that defining new arguments is as simple as updating a variable that maps arguments to functions. The tool can then automatically resolve the new argument, and will also print it out in help information.

When building, the script internally keeps track of file changes to speed up compilations. I go into more detail about why you would want to do that [here](#compile-times).

## Plans
= Track and recompile shaders
- More CLI options

# Compile Times
I have done a lot of work on the engine to improve compile times. The methods used include:
- Using shared libraries
- Lazily invoke CMake
- Reducing header file footprints
- Using precompiled headers
- Compiling with `-O2`

<!-- TODO: not sure how to word this -->
Compile times have improved so much that optimized builds are almost as fast to compile as debug builds.

## Performance
Incremental builds used to take 10+ seconds. Now, they take less than two:
```
...\Quark>quark build debug
...
[2/2] Linking CXX shared library plugins\spaceships\spaceships\spaceships.dll
- Finished building debug build
Build took:  1.1742632389068604 s
...
```
This is on a Ryzen 7 1700x and average SATA SSD.

## Methods
The three largest speedups in compile times come from using shared libraries, lazily invoking CMake, and reducing header file footprints.

The engine was already built in mind to support plugins, so shared libraries were the obvious way to go. The benefit here is that we don't need to do as much when linking, so things compile faster. We technically might lose some performance at runtime, but I make up for this by inlining simple functions.

CMake was adding around a second to the compile time per plugin, even if nothing changed. In contrast, the system I have implemented takes only a few milliseconds. It works by comparing the list of last-modified times to the previous times recorded. It then saves the new times out to disk. If it found a change, it invokes CMake; otherwise, it does nothing.

Some further optimizations have been made by shrinking the amount of includes in headers. Since C++ effectively copy-pastes the file when using `#include`, I was able to get significant speedups to plugin compile times by just `#include`'ing less. Some further optimizations can be made by using precompiled headers. Since PCH processes headers into a faster intermediate representation, we get another small speedup by doing this.

Finally, compiling with `-O2` helps speed things up over `-O3`, while not losing any performance.

# Arena Based Memory Management

Arenas are fast linear allocators. They can be used for organizing allocations into shared lifetimes. They can be explicitly passed to functions to be used for memory allocation. Arenas is simple and predictable, and offer a base for composing complex operations.

## Algorithm
A great overview the algorithm can be found [here](https://www.gingerbill.org/article/2019/02/08/memory-allocation-strategies-002/).

My arena implementation differs in that it allocates a large (>4 GB) block of virtual address space and lazily commits memory as needed. Additionally, arenas are fetched from a pool with new ones being initialized as needed. This approach gives me the ablity to resize arenas without needing to copy over any data. 

## Using Arenas
Arenas are primarily useful in offering a way to organize allocations together. Most allocations in games and game engines have simple lifetimes and arenas map well to this. By default, Quark breaks allocations into four categories: `global_arena`, `level_arena`, `frame_arena`, and scratch arenas.

The UI system in Quark builds triangle lists for the GPU to render. Since UI data can change dynamically up to every frame, the engine uses the `frame_arena` for temporary allocations.

allows customizable capacities for entities and material batches. Since these values are unknown beforehand, the engine uses the `global_arena` to dynamically allocate these at runtime.

Using this approach keeps allocations organized and makes it clear how long allocations are supposed to live.

Functions that allocate an unknown amount of memory are explicit and require an arena.

Arenas can be used for scratch data.

The first place I use arenas is for grouping common allocations into different lifetimes. Quark offers a `global_arena()`, `level_arena()`, and `frame_arena()`.

The frame arena is useful in quark for the material batching system where it is used to dynamically allocate

In most scenarios, the frame arena is sufficient for 

# Job Scheduler