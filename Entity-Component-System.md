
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
