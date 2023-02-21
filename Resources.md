## Introdution
This page catalogs the main external resources and technologies I have found useful while developing the engine. It contains a list of the libraries currently being used, languages being used, tools being used, and links to websites I have found helpful.

## Third-Party Libraries
These are the third-party libraries I am currently using in the engine:
- [glfw](https://github.com/glfw/glfw)
- [VulkanMemoryAllocator](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator)
- [Vulkan](https://www.vulkan.org/)
- [vk-bootstrap](https://github.com/charles-lunarg/vk-bootstrap)
- [stb](https://github.com/nothings/stb)
- [meshoptimizer](https://github.com/zeux/meshoptimizer)
- [lz4](https://github.com/lz4/lz4)
- [miniaudio](https://github.com/mackron/miniaudio)
- [qoi](https://github.com/phoboslab/qoi)
- [tinyobjloader](https://github.com/tinyobjloader/tinyobjloader)
- [ttf2mesh](https://github.com/fetisov/ttf2mesh)

## Languages
These are the languages I am currently using in the engine:
- C++
- Python
- GLSL

## Tools
These are the tools I am currently using in the engine:
- [Neovim](https://neovim.io/) (current editor of choice)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Visual Studio](https://visualstudio.microsoft.com/)
- [LLVM](https://llvm.org/) (For clang and clangd)
- [CMake](https://cmake.org/)

## Graphics
https://vulkan-tutorial.com/  
Great tutorial that initially got me started with Vulkan. Covers everything from setting things up to getting your first things rendered. Beginner friendly.

https://vkguide.dev/  
Great overview of the more modern ways of programming Vulkan. Helped me get started with the rendering part of the engine. Also has a list of great resources that you should check out.

https://zeux.io/2020/02/27/writing-an-efficient-vulkan-renderer/  
Great article covering some of the more technical aspects of Vulkan. Helped with a lot of the technical decisions in relation to the renderer.

https://learnopengl.com/
Great resource for general graphics information. Even though it is specific to OpenGL, there is enough general information in here to be super useful.

## Shaders
https://thebookofshaders.com/  
Covers the basics of writing shaders and more advanced techniques.

https://knarkowicz.wordpress.com/2016/01/06/aces-filmic-tone-mapping-curve/  
ACES tone mapping. Includes an implementation and explanation.

https://github.com/WindowsVista42/Lizard-Wizard-Parberry-4210/tree/main/Lizard-Wizard/My%20Game/Shaders  
Shaders I wrote for a previous project. I have translated a lot of the code over to this project.

## Memory Allocation
https://www.gingerbill.org/article/2019/02/01/memory-allocation-strategies-001/  
The first part of a six-part memory allocation series covering different memory allocation techniques. Helped demystify the process of writing my own memory allocators.

https://www.rfleury.com/p/untangling-lifetimes-the-arena-allocator/  
In-depth overview of arena allocators. Helped me implement my own arena allocator pool that I currently use in the engine.

## Programming
https://handmadehero.org/  
The entire process of making a game engine, on video. This is what initially motivated me to start making my own game engines.

https://www.dataorienteddesign.com/dodmain/  
Super helpful book on "data-oriented design." Helped me design some of my systems to use the CPU more optimally while still keeping things simple.

## Math
https://blog.molecular-matters.com/2013/05/24/a-faster-quaternion-vector-multiplication/  
Fast algorithm for quaternion-point rotation.

https://www.euclideanspace.com/maths/algebra/  
Not specific to game engines, but contains super helpful explanations for math commonly found in game engines. I found it extremely helpful for deriving the right formulas for my engine's math library.