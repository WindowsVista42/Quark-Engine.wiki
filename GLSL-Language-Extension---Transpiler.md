## Introduction
For this project, I built a GLSL language extension/transpiler with the ability to include other files and put related shaders in the same file. I built it using a python script to convert engine shaders to separate `.vert` and `.frag` files. It then takes these files and compiles them to spirv, in parallel, using `glslangValidator`.

## Explanation
```glsl
// INCLUDE: DEFAULT
// SHADER_TYPE: DEFAULT
// PUSH_CONSTANT: CUSTOM
// WORLD_DATA: SIMPLE
```
At the top of every shader file, we state other files that we want to include. These files by default live in their respective `quark_engine/shaders/[INCLUDE_NAME]` folder. For example, an `ls` in `/shaders/include` gives:
```
default.glsl simple.glsl
```
And at any point, if I want to include one of these files I can write:
```
// INCLUDE: [FILENAME]
```
Which must go at the top of the file.

By default `// INCLUDE: DEFAULT` will grab `/shaders/include/default.glsl` and will paste that file under the include definition.

The way I break up includes will probably change in the future, but I made sure that was easy to do. The system allows you to configure which folders to pull from by changing a single variable.

```glsl
// normal glsl code defining shader inputs ...

// SECTION: VERTEX

void main() {
  // grab index ...
  // grab position, rotation, scale using index ...

  // do some world-space calculations
  WORLD_POSITION = rotate(VERTEX_POSITION * scale, rotation) + position;
  WORLD_NORMAL = rotate(VERTEX_NORMAL, rotation);
  WORLD_UV = VERTEX_UV;

  // calculate the screen-space position
  POSITION = MAIN_VP * vec4(WORLD_POSITION, 1.0f);
}

// SECTION: FRAGMENT

// fragment shader code ...
```

The area between the `// SECTION: VERTEX` and `// SECTION: FRAGMENT` attributes define the vertex shader. All of the code in this section will only be copied over to the vertex shader. Code before this section is copied over to both shaders.

The vertex shader also uses an included `rotate()` function. It rotates a vec3 by a quaternion using [this implementation](https://blog.molecular-matters.com/2013/05/24/a-faster-quaternion-vector-multiplication/).

The rest of the file looks like this:
```glsl
// vertex shader code ...

// SECTION: FRAGMENT

void main() {
  // Uses included aces() tone mapping function
  COLOR = aces(instances[INDEX].color);
}
```
The fragment section starts at `// SECTION: FRAGMENT` and ends at the end of the file.

The aces tone mapping function used was included from another file, and was translated to GLSL using [this implementation](https://github.com/TheRealMJP/BakingLab/blob/master/BakingLab/ACES.hlsl).

## Plans
- Consolidate includes a bit better
