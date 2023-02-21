## Introduction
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
