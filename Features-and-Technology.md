This section explains a number of features and technologies that I have implemented for the engine.

## Bindless GPU Driven Forward Renderer

### Goals:
- Use the GPU efficiently
- Optimize for memory bandwidth
- Simplify the CPU → GPU data pipeline
- Lots of material types
- Support MSAA and transparency natively

### Methods:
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

## Entity Component System
For Quark I have written a custom entity component system. Earlier in the project, I was using [EnTT](https://github.com/skypjack/entt) (definitelly check it out), but felt I could simplify things, so I developed my own.

The entity component system I developed is based on bitsets and was designed with CPU intrinsics in mind. As well, pointers to components are also stable which is useful for libraries like Bullet3. Instead of needing to allocate and store physics objects separately, we can pass a pointer to the storage directly.

### Algorithm Explanation
The algorithm is straightforward and only consists of a few parts. I was able to implement it in one day. And by the next day, I was able to implement a serialization/deserialization mechanism on top of it.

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
This utilizes GCC/Clang's `__builtin_ctz` method to find the index of the last 1 bit in the group. Once we calculate the index, we can zero the bit, then apply the update function to the entity. Once we have no more entities that match the group, the archetype will equal zero, and we can continue to the next group.

### Performance
For the rendering benchmark on my machine, the entity component system is able to process 225k entities in ~3.5ms. The algorithm is already ~3.5x faster than it used to be from some simple optimizations, with room to grow. Further optimizations could use SIMD to process entities in even larger batches, but for now, the performance is good enough.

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

### Closing Statement
The decision to develop a custom entity component system for Quark has proven to be a wise one. By building the solution for the specific use case, I was able to optimize it for the intended task. The use of a bitset has allowed for efficient composition and iteration; while also providing stable pointers that make interfacing with external libraries easier. The new system also made it possible to implement features that would have previously been difficult to implement. So far, I am extremely happy with how this system has turned out and will continue developing it further.

## Game State Serialization and Deserialization
- Write entity component system to memory
- Write global resources to memory
  - Store in special ".static" section
  - Find “.static” sections at runtime
- Compress
- Write out to disk

###### Spaceships demo can do this in less than 50ms on an SSD!

## GLSL Language Extension / Transpiler
For this project, I built a GLSL language extension/transpiler with the ability to include other files and put related shaders in the same file. I built it using a python script to convert engine shaders to separate `.vert` and `.frag` files. It then takes these files and compiles them to spirv, in parallel, using `glslangValidator`.

### Using it in Practice
I break down how it works in practice, and what the tool does at each step.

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

---

## CLI Tooling
The engine uses a python script to simplify the building and package process for games. This means that a user will almost never have to wrangle with C++ build systems.

The script offers a simple API for doing common tasks like:
- Building
- Running
- Managing plugins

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

When building, the script internally keeps track of file changes to speed up compilations. I go into more detail about why you would want to do that [here](#compile-speed-optimizations).

---

## Compile Speed Optimizations
I have done a lot of work on the engine to improve compile times. The methods used include:
- Using shared libraries
- Lazily invoke CMake
- Reducing header file footprints
- Using precompiled headers
- Compiling with `-O2`

<!-- TODO: not sure how to word this -->
Compiling has improved so much that optimized builds are almost as fast to compile as debug builds.

### Performance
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

### Overview of Methods
The three largest speedups in compile times come from using shared libraries, lazily invoking CMake, and reducing header file footprints.

The engine was already built in mind to support plugins, so shared libraries were the obvious way to go. The benefit here is that we don't need to do as much when linking, so things compile faster. We technically might lose some performance at runtime, but I make up for this by inlining simple functions.

CMake was adding around a second to the compile time per plugin, even if nothing changed. In contrast, the system I have implemented takes only a few milliseconds. It works by comparing the list of last-modified times to the previous times recorded. It then saves the new times out to disk. If it found a change, it invokes CMake; otherwise, it does nothing.

Some further optimizations have been made by shrinking the amount of includes in headers. Since C++ effectively copy-pastes the file when using `#include`, I was able to get significant speedups to plugin compile times by just `#include`'ing less. Some further optimizations can be made by using precompiled headers. Since PCH processes headers into a faster intermediate representation, we get another small speedup by doing this.

Finally, compiling with `-O2` helps speed things up over `-O3`, while not losing any performance.

---

## Arena Based Memory Management
- Arenas
- Fast
- Virtual addressing
- Predictable behavior

![](lifetimes.png)

## Plugins / Modding