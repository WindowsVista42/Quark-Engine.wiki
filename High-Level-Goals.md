# High-Level Goals
This section describes the high-level goals I have for the engine.

## Make the Engine Enjoyable to Use
Starting this project, I wanted the engine to be easy and joyful to use. To do this, I had a couple of goals in mind:
- Keep simple things simple
- Don't get in the way
- Keep it predictable
- Keep it fast to compile

My reasoning is that these all make programming less frustrating. Having to wrestle with the game engine to get simple things done is not fun for anyone. Things that are easy in C++ should remain easy. Fast compile times are also helpful for games since quick turnaround times speed up production.

## Write the Engine Modularly
A specific goal I had in mind was to support the ability to easily write plugins. Writing the engine modularly with shared libraries allows this feature to exist. But, not only do we get plugins we also get faster compile times.

## Use Language Features Only When Needed
I belive that game engine APIs should be as simple to use as possible. For Quark I have settled on a "C-Style" of C++. I prefer to write code resembling plain C if I do not need C++ language features. Doing things this way has simplified the APIs and made refactoring easier.

## Use Third Party Libraries Minimally
My final goal was to minimize the use of third-party libraries. If the point is to learn about making game engines, then I should try to make game engine technologies as well.

For Quark, I typically only use libraries for things I have written in the past, or libraries that solve hard problems well. An example of the former would be [vk-bootstrap](https://github.com/charles-lunarg/vk-bootstrap) for initializing Vulkan, and an example of the latter would be [meshoptimizer](https://github.com/zeux/meshoptimizer) for optimizing meshes.

For a complete list of third-party libraries I am using, check out the [Third Party](#third-party) section.

# Engine Features / Technologies
<!-- Check that I reference everywhere as cool features/technology, or just go through and choose ONE -->
I have implemented a number of cool features and technologies for the engine that I explain here.