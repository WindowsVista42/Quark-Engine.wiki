# Introduction
This page overviews the engine architecture for Quark. In short, Quark is broken up into four layers: core, platform, engine, and plugins. The following sections detail the roles of each layer, provide code examples, and give perspective on why things are done this way.

# Core Layer
The core layer provides C++ utilities, math functions, typedefs. It is compiled as a static library and gets linked in all layers above it.

## API Examples
### Typedefs
```c++
using u8    = uint8_t;
using u16   = uint16_t;
using u32   = uint32_t;
using u64   = uint64_t;
using usize = uintptr_t;
```
Here I am just showing some of the typedefs that I like to use. I personally like the style of `u*` for unsigned integers and use it for other base types.

### Math Library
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
Here I am showing part of the "GLSL-inspired" math library I have worked on. The naming convention is simple and follows two rules:
1. If the operation has a concise mathematical name, use the mathematical name. (Example: `conjugate`)
2. Otherwise, follow a `type_operation` convention. (Example: `quat_forward`)

Keeping APIs to simple rules like this keeps things predictable for the user, making the API easier to work with.

### Defer Statement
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
It's a defer statement! It's from this [article](https://www.gingerbill.org/article/2015/08/19/defer-in-cpp/).

It lets you write code like:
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
We can use it to group related operations together, like allocation and freeing. But, it's useful anytime you want something to run on scope-exit. This can be allocation and freeing, as seen here, or it could be opening and closing a file, printing debug information, etc. This implementation even allows you to pass a block that gets run.

# Platform Layer
This layer is intended to contain an OS-independent API with OS-dependant implementations. It is a shared library with inline functions for things that need to be performant.

## Components
This layer contains components for:
- Windows
- Input
- Shared libraries
- Memory allocation
- Timing
- Files
- Thread pool
- Arena allocator pool
- Logging

This layer also uses my [ThreadPool](https://github.com/WindowsVista42/ThreadPool) library. This library offers a high-performance thread pool with a very simple API. You can read more about it on the [Open Sourced Libraries](https://github.com/WindowsVista42/Quark-Engine/wiki/Open-Sourced-Libraries) page.

## API Examples
### User Input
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

This shows an example of input API being used. Like everything else in the engine, it's intended to be as simple as is reasonable. Even without the documentation, it should be easy to figure out what functions do at a glance.

### Memory Allocation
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
This is showing the OS memory allocation API. This API is built with virtual addressing in mind since modern x64 computers and operating systems support it natively. This API is particularly useful for my implementation of arena allocators, where virtual addressing eliminates the need to move data when resizing.

# Engine Layer
The engine layer serves as the hub for all of the engine code. Things such as the entity component system and renderer live here. This layer is compiled into a dynamic library and contains inline functions for things that should be fast. This layer is intended to contain zero platform-specific code, as that job is delegated to the platform layer. When writing code for this layer, I don't have to worry about which platform I am running on, and can expect things to behave consistently. 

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

## API Examples

### Gpu Buffer Abstraction
```c++
// Used to declare the intended use case for a buffer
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

// Create info for buffers
struct BufferInfo {
  BufferType type;
  u32 size;
};

// Represents an actual GPU buffer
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
This example shows my current GPU buffer abstraction. Since Vulkan requires you to be explicit about how things are going to be used, I have defined a `BufferType` type. This type is used in the `BufferInfo` struct to declare the intended use case for a set of buffers. Since `BufferType` maps to numbers ranging from 0 to 7, I can use a lookup table to query for the right flags when creating the buffer internally.

The `create_buffers()` function is designed to create multiple buffers into a user-supplied array with the same info. This is important for frame overlapping since we need separate buffers to assure that we don't cause a data race while rendering.

The rest of the functions are there to make basic operations on buffers simple.

### Helper Macros
```c++
// -- Global Resource Declaration (in .hpp)

declare_resource(EcsContext,
  // implementation details...
);

// -- Global Resource Definition (in .cpp)

define_resource(EcsContext, {
  // default values...
});

// Component and material type declarations/definitions
// follow this pattern. However, we also call update_xyz()
// to initialize them at runtime:

update_component(Transform);
```
The engine layer declares a handful of helper macros to make declaring global resources, component types, and material types easier. The system is broken into two parts: declaration and definition. We declare the data types in a header and then define where the data will live in a source file. Since the engine uses shared libraries, this distinction is largely a requirement since we have to make sure variables actually exist somewhere in the library.

These macros are intended to be unobtrusive by only changing the syntax, not the overall semantics, of declaring and defining variables.

### Templates
```c++
template <typename... T>
struct Include {};

template <typename... T>
struct Exclude {};

template <typename... I, typename... E, typename F>
void for_archetype(Include<I...> incl, Exclude<E...> excl, F f);
```
Overall, the codebase tries to minimize template usage to places that truly need type information. One such place is when iterating over groups of entities by archetype.

The entity component system internally assigns integer IDs to components for simplicity and performance. Grabbing the corresponding ID for any component is as simple as putting `ComponentType::COMPONENT_ID`. Variadic templates are the simplest solution I have found to this problem so far. Ideally, I could use a macro since they compile faster, but they don't map to this problem well since I want separate include and exclude lists.

# Plugin Loader
The plugin loader is used to run games in the engine. It's a standalone executable that searches for plugins in the current directory and loads them. Once all files have been exhausted, it initializes the engine and runs it.

Plugin support not only makes modding possible but it allows simplifies the creation of games since everything is just a mod. Editors and libraries can additionally be created as plugins to allow for optional features.

## Plugin Creation
Creating a plugin only requires a `mod_main()` function to be defined somewhere in the shared library. The plugin loader will then automatically pick up on this and run the `mod_main()` function to load the plugin.

Since `mod_main` is a macro, defining a plugin just requires putting the following in a source file.
```c++
mod_main() {
  // add jobs, do some basic initialization, etc ...
}
```
Once a `mod_main` is defined, plugins only have to add jobs to the job scheduler and do any basic pre-engine initialization they might want to do.

# Further Reading
Many of the systems I have developed for the engine were barely mentioned here. For example, this section doesn't mention the custom entity component system I created, or how I was able to make my renderer fast using simple algorithms.

If you are curious for more details, check out some of the pages under **Technologies and Features** on the sidebar.