## Introduction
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
