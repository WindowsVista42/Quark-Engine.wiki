## Introduction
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
