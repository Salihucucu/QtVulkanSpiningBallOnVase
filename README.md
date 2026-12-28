# Vulkan Renderer in a Qt Window

A small Vulkan renderer running inside a Qt 6 `QVulkanWindow`. A point light orbits a vase and changes colour as it moves.

The `Lve` classes are based on Brendan Galea's [Little Vulkan Engine](https://github.com/blurrypiano/littleVulkanEngine) tutorial series, adapted here to work with Qt's Vulkan window instead of GLFW.

## What it does

- Loads an OBJ model with tinyobjloader and draws it with diffuse point lighting
- Draws the light as an alpha-blended billboard in a second pipeline
- Keeps one uniform buffer and descriptor set per frame in flight
- Embeds the compiled SPIR-V shaders in the executable as Qt resources

`Lve/lve_qt_renderer.cpp` holds the Qt integration and the frame loop.

## Build

Requires Qt 6, the Vulkan SDK, GLM, and CMake 3.16+. Developed on Windows with MSVC 2022 and Qt 6.10.

```bash
cmake -B build
cmake --build build
```

Run the program from the `build` folder, because it loads `models/flat_vase.obj` by relative path.

`main.cpp` selects the GPU with `setPhysicalDeviceIndex(1)`. If your machine has a single GPU, change it to `0`.
