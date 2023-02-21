# Introduction
This page overviews the engine architecture for Quark. In short, Quark is broken up into four layers: core, platform, engine, and plugins. Each layer serves a specific role for the whole engine, which I detail here.

# Core Layer
The core layer is intended to provide general C++ utilities and math functions. This is also a static library for performance reasons.

## Components
- GLSL-inspired math library
- C++ helpers
- Typedefs
- Utility #defines

## API Examples
```c++
using u8    = uint8_t;
using u16   = uint16_t;
using u32   = uint32_t;
using u64   = uint64_t;
using usize = uintptr_t;
```
Here I am just showing some of the typedefs that I like to use. Personally, I like the style of `u*` for unsigned integers and other base types, and have grown used to it.

---

```c++
// Return the forward vector of a quaternion
vec3 quat_forward(quat a);

// Return the right vector of a quaternion
vec3 quat_right(quat a);

// Return the up vector of a quaternion
vec3 quat_up(quat a);

// Return the conjugate of a quaternion
quat conjugate(quat a);

// Return a normalized quaternion
quat normalize(quat a);
```
Here I am showing some of the "GLSL-inspired" math libraries I have worked on. The naming convention follows a few simple rules:
1. If the operation has a concise mathematical name, use the mathematical name.
2. Otherwise, follow a `type_operation` convention.

As we can see, `conjugate` follows rule 1, and `quat_forward` follows rule 2. I try to keep the rest of the engine to simple conventions like this as it makes the API more predictable.

```c++
// https://www.gingerbill.org/article/2015/08/19/defer-in-cpp/
template <typename F>
struct privDefer {
  F f;
  privDefer(F f) : f(f) {}
  ~privDefer() { f(); }
};

template <typename F>
privDefer<F> defer_func(F f) {
  return privDefer<F>(f);
}

#define DEFER_1(x, y) x##y
#define DEFER_2(x, y) DEFER_1(x, y)
#define DEFER_3(x)    DEFER_2(x, __COUNTER__)
#define defer(code)   auto DEFER_3(_defer_) = defer_func([&](){code;})
```

Finally, I use this one all the time, it's a defer statement! It's from an [article](https://www.gingerbill.org/article/2015/08/19/defer-in-cpp/) by ginger bill and it lets you write code like this:

```c++
// Normal way:
void* contrived_example = malloc(contrived_amount);
// 100s of lines later ...
free(contrived_example); // Easy to forget to do this!

// Using a defer statement:
void* contrived_example = malloc(contrived_amount);
defer(free(contrived_example)); // Much easier to remember since it's right after the malloc
// 100s of lines later ...
// *defer statement runs and contrived_example is freed on scope exit*
```

It's helpful when you have operations you might want to group together, like allocating and freeing.

# Platform Layer
This layer is intended to contain an OS-independent API with OS-dependant implementation all. It is a shared library with inline functions for things that need to be performant.

## Components
- Windows
- Input
- Shared libraries
- Memory allocation
- Timing
- Files
- Thread pool
- Arena allocator pool
- Logging

This layer contains APIs for OS abstractions but also contains a thread pool and arena allocator pool. The thread pool is using my [ThreadPool](https://github.com/WindowsVista42/ThreadPool) library. This library offers a high-performance thread pool with a very simple API. You can read more about it in the [ThreadPool](#threadpool---windowsvista42threadpool) section.

## API Examples
```c++
// Returns true if the key is currently down
bool is_key_down(KeyCode key);

// Returns true if the mouse button is currently down
bool is_mouse_button_down(MouseButtonCode key);

// Returns true if the gamepad button is currently down
bool is_gamepad_button_down(u32 gamepad_id, GamepadButtonCode key);

// Returns the current 2d mouse position delta between now and the last time 
// events were polled
vec2 get_mouse_delta();

// Returns the current 2d mouse position in pixels
vec2 get_mouse_position();
```

This is just showing some of the input API. Like everything else with the engine the API is intended to be very simple to use.

```c++
// Return a pointer to a valid virtual address space from the operating system
// You can call os_commit_mem() to commit physical memory to this address
u8* os_reserve_mem(usize size);

// Release the virtual memory space from the address
void os_release_mem(u8* ptr);

// Commit physical memory to the address
// You should call os_reserve_mem() beforehand to reserve virtual address
// space, then pass in the pointer returned
void os_commit_mem(u8* ptr, usize size);

// Decommit physical memory from the address
void os_decommit_mem(u8* ptr, usize size);
```

This is showing the OS memory allocation API. Since modern x64 computers and operating systems support virtual addressing this API is built with that in mind. The virtual addressing functions are particularly useful for my implementation of arena allocators. They use virtual addressing to remove the need to copy data when resizing the internal memory pool.

## See also
- [ThreadPool](https://github.com/WindowsVista42/Quark-Engine/wiki/Open-Sourced-Libraries#threadpool)
- [Arena Based Memory Management](https://github.com/WindowsVista42/Quark-Engine/wiki/Features-and-Technology#arena-based-memory-management)

# Engine Layer

## Components
- Renderer
- Entity component system
- Job scheduler
- Material and effect systems
- User interface
- Audio
- Particle system
- Game state serialization and deserialization
- Asset manager
- Dynamically linked with inlined functions
- No platform-specific code

```c++
// Gpu Buffers

declare_enum(BufferType, u32,
  Uniform      = 0,
  Storage      = 1,
  Upload       = 2,
  Vertex       = 3,
  Index        = 4,
  Commands     = 5,
  VertexUpload = 6,
  IndexUpload  = 7,
);

struct BufferInfo {
  BufferType type;
  u32 size;
};

struct Buffer {
  // ...
};

engine_api void create_buffers(Buffer* buffers, u32 n, BufferInfo* info);

engine_api void* map_buffer(Buffer* buffer);
engine_api void unmap_buffer(Buffer* buffer);

engine_api void write_buffer(Buffer* dst, u32 dst_offset_bytes,
                              void* src, u32 src_offset_bytes, u32 size);
engine_api void copy_buffer(VkCommandBuffer commands, Buffer* dst, u32 dst_offset_bytes,
                            Buffer* src, u32 src_offset_bytes, u32 size);
```

```c++
// Rendering

void begin_frame();
void end_frame();

void begin_main_depth_prepass();
void end_main_depth_prepass();

void begin_main_color_pass();
void end_main_color_pass();
```

```c++
inline void push_drawable(u32 material_id, Drawable* drawable, u32 material_index);
inline void push_drawable_instance(u32 material_id, Drawable* drawable, void* material_instance);

template <typename T>
void push_drawable_instance(Drawable* drawable, T* material_instance);

void build_material_batch_commands();
void draw_material_batches();
```

```c++
// -- Global Resource Declaration (in .hpp)

declare_resource(EcsContext,
  // implementation details...
);

// -- Global Resource Definition (in .cpp)

define_resource(EcsContext, {
  // default values...
});

// Component and material type declarations / definitions
// follow this pattern. However we also call update_xyz()
// to initialize them at runtime:

update_component(Transform);
```

```c++
// Entity Component System

u32 create_entity(bool set_active = true);
void destroy_entity(u32 entity_id);

void  add_component_by_id(u32 entity_id, u32 component_id, void* data);
void  remove_component_by_id(u32 entity_id, u32 component_id);
void* get_component_by_id(u32 entity_id, u32 component_id);
bool  has_component_by_id(u32 entity_id, u32 component_id);
// ...

// #define for convenience
#define get_component(entity_id, type) // defined in internal/ecs.hpp
// ...

// Archetype iteration

template <typename... T>
struct Include {};

template <typename... T>
struct Exclude {};

template <typename... I, typename... E, typename F>
void for_archetype(Include<I...> incl, Exclude<E...> excl, F f);
```

## See also
- [Bindless GPU Driven Forward Renderer](https://github.com/WindowsVista42/Quark-Engine/wiki/Features-and-Technology#bindless-gpu-driven-forward-renderer)
- [Entity Component System](https://github.com/WindowsVista42/Quark-Engine/wiki/Features-and-Technology#entity-component-system)
- [Game State Serialization and Deserialization](https://github.com/WindowsVista42/Quark-Engine/wiki/Features-and-Technology#game-state-serialization-and-deserialization)

# Plugin Loader
- Automatically load and run plugins
- All user-level code is just a plugin
- Optional editor in the future
- Optional physics based on need