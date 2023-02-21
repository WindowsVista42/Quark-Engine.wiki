This section explains a number of features and technologies that I have implemented for the engine.
# Generic Input Actions
- Treat all actions as 0 to 1
- bind multiple inputs to an action
- support keyboard, mouse, and joystick inputs all in one place

# Job Scheduler
- Create a list of jobs to run in the engine. global init, global deinit, init, deinit, update
- Handle changes between sets of job lists
- Gather some performance statistics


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