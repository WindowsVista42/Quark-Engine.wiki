## Introduction
Arenas are fast linear allocators. They can be used for organizing allocations into shared lifetimes. They can be explicitly passed to functions to be used for memory allocation. Arenas is simple and predictable, and offer a base for composing complex operations.

## Algorithm
A great overview the algorithm can be found [here](https://www.gingerbill.org/article/2019/02/08/memory-allocation-strategies-002/).

My arena implementation differs in that it allocates a large (>4 GB) block of virtual address space and lazily commits memory as needed. Additionally, arenas are fetched from a pool with new ones being initialized as needed. This approach gives me the ablity to resize arenas without needing to copy over any data. 

## Using Arenas
Arenas are primarily useful in offering a way to organize allocations together. Most allocations in games and game engines have simple lifetimes and arenas map well to this. By default, Quark breaks allocations into four categories: `global_arena`, `level_arena`, `frame_arena`, and scratch arenas.

The UI system in Quark builds triangle lists for the GPU to render. Since UI data can change dynamically up to every frame, the engine uses the `frame_arena` for temporary allocations.

## WIP