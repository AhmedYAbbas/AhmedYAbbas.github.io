---
title: 'Timefall'
description: "My C++ game engine. I rebuilt its renderer on Vulkan 1.4 behind my own render hardware interface: bindless resources, Slang shaders, multiview PCSS shadows and golden-image regression tests."
summary: "C++ engine with a Vulkan 1.4 renderer behind a custom RHI, a Dear ImGui editor and hot-reloaded C# scripting."
date: "2023-07-06"
weight: 1
featured: true
showToc: true
TocOpen: false
cover:
    image: Images/timefall_vulkan_sponza.jpg
    alt: 'Sponza rendered by Timefall''s Vulkan renderer'
    caption: 'Sponza at 1080p on the Vulkan renderer. This frame is the golden image for the regression test described below.'
tags: ["C++", "Vulkan", "Slang", "Rendering", "Engine Architecture", "C#"]
categories: [Programming, Game Engines]
---

Timefall is the C++ game engine I have been building for about three years. It started from The Cherno's [Game Engine series](https://www.youtube.com/playlist?list=PLlrATfBNZ98dC-V-N3m0Go4deliWHPFwT) and has grown well beyond it: a 2D/3D engine with a physically based renderer, a Dear ImGui editor and hot-reloaded C# gameplay scripting.

Over six weeks in August and September 2026 I moved the renderer from OpenGL to **Vulkan 1.4**, behind a render hardware interface (RHI) I designed for it. This page is about how that renderer is put together and how I keep it correct.

{{< stats "5.7M|triangles in the Sponza test scene" "1,798|draw calls per frame, 1,347 of them shadow" "8|lights, 5 of them casting shadows" "132|commits in the six-week port" >}}

## The port in six weeks

I did not add Vulkan next to OpenGL. On day two I deleted the OpenGL backend and brought every feature back through the new RHI, so nothing could keep depending on OpenGL by accident.

- **Aug 9:** Vulkan instance, device, VMA and limits query.
- **Aug 10:** OpenGL backend deleted.
- **Aug 13:** the editor boots on Vulkan, with Dear ImGui.
- **Aug 16:** Slang to SPIR-V with reflection, pipelines built from reflection, shader hot reload.
- **Aug 20 to 22:** the 2D batch renderer, then the forward PBR path, on bindless textures.
- **Aug 23:** image-based lighting baked on the GPU.
- **Sep 9 to 11:** cascaded, spot and point shadows with PCSS. The last GLSL file leaves the tree.
- **Sep 12:** golden-image regression testing.

## Architecture

The engine talks to a small set of backend-agnostic types in `Timefall/RHI`: `RenderDevice`, `CommandList`, `GpuBuffer`, `Texture`, `RenderTarget` and `GraphicsPipeline`. Each one hides its Vulkan implementation behind a private `Impl`, so no Vulkan header leaks into renderer or editor code.

![Timefall renderer architecture: editor and scripts on top, the renderer in the middle, the RHI below it and the Vulkan 1.4 backend at the bottom](/Images/timefall_architecture.svg)

- **One frame clock.** Every frame in flight signals a rising frame value. Anything the GPU might still be using is destroyed through a deferred deletion queue once its frame has retired. GPU-to-CPU readback runs on the same clock: a copy recorded in frame N is readable once N retires, with no fences at the call site.
- **Memory.** Buffers and textures are allocated through VMA. A per-frame bump allocator is the single source of streaming memory (vertex streams, uniform slices, per-draw arrays) and is reset only after its frame slot has been proven retired. Uploads go through a staging ring with row-chunked image copies, and mips are generated on the GPU.
- **Image layouts** are tracked per subresource, so passes can target a single layer and mip, and transitions are inserted automatically when a render target is used.

## Binding model

All pipelines share one canonical layout prefix: a per-frame uniform slice, a per-pass uniform set, and a bindless set holding 2D textures, arrays and cube arrays. Samplers live in fixed slots, including a hardware comparison sampler for shadow lookups. Per-draw data reaches shaders through push constants and buffer device addresses, so a draw call binds almost nothing.

## Shaders

Shaders are written in [Slang](https://shader-slang.org/) and compiled to SPIR-V with reflection. Graphics pipelines are built from that reflection data instead of hand-written layouts. Compiled SPIR-V is cached by content hash, edited shaders hot-reload and rebuild their pipelines, and every shader is validated during the MSBuild pass, so a broken shader fails the build instead of the frame. Lighting, IBL and shadow code are shared Slang modules.

## Lighting and shadows

- **Shading:** metallic-roughness Cook-Torrance (GGX, Smith, Schlick) with energy compensation, geometric specular anti-aliasing and normal mapping, in forward opaque and sorted blended passes.
- **HDR:** an RGBA16F scene target resolved with exposure and a choice of tonemappers: Reinhard, Hable, ACES, AgX and Khronos PBR Neutral.
- **Image-based lighting:** the sky's equirectangular HDR is baked on the GPU into a skybox cube, a diffuse irradiance cube and a GGX-prefiltered specular cube. The baked cubes are read back and stored in a small `.tfenv` cache format, so a scene loads its lighting instead of re-baking it.
- **Sun shadows:** four cascades rendered in a single multiview pass into a depth array.
- **Spot shadows:** packed into an atlas, with caster compaction and casters grouped by bias, rendered as chunked multiview passes.
- **Point shadows:** a cube array, with all six faces rendered in one multiview pass.
- **Filtering:** hard shadows or PCSS soft shadows for every light type, each PCSS tap using the hardware comparison sampler for a 2x2 PCF.

## Keeping it correct: golden-image regression tests

The editor has a `--regression` mode. A test case is a small YAML file naming a scene, a resolution, warm-up and timing frames, and tolerances. The editor renders the scene, reads the frame back through the RHI and compares it with a committed golden image:

- a pixel fails when its largest channel difference passes a threshold, and the case fails when too many pixels fail;
- it reports PSNR and writes a diff image, with differences painted red and amplified ten times;
- it also checks renderer counters such as draw calls, shadow draws, triangles, lights and cascades against the golden run;
- it exits with a status code, so it can run unattended.

Sponza is the first case. Its golden image is the picture at the top of this page.

## Profiling and tools

- **Tracy** CPU and GPU zones, with calibrated Vulkan timestamps, plus RAM and VRAM tracking by category in the editor's profiler panel.
- **RenderDoc** in-app capture from inside the editor.
- **Click-to-select** reads the entity ID under the cursor back from the GPU a frame later, so picking never stalls the frame.

![The Timefall editor with its profiler panel](/Images/timefall_pbr_scene.jpg)
*The editor with the profiler panel open: per-pass CPU timings, draw-call and memory statistics. This capture is from the earlier OpenGL renderer.*

## Scene, scripting and editor

- **Scene:** an entt-based ECS with a parent/child transform hierarchy.
- **Scripting:** C# gameplay code on .NET 9, hosted in-process through `hostfxr`, with assembly hot reload. Scripts cover transforms, components, input, scene loading and 2D physics through Box2D.
- **Editor:** scene hierarchy, inspector, content browser, a viewport with gizmos and picking, and Edit, Play and Simulate states.

To prove the scripting layer, I wrote a complete Tetris on top of it in C#: [TetrisClone-Timefall](/projects/tetris_clone_timefall/).

![PBR material test scene in the Timefall editor](/Images/timefall.jpg)
*Material test scene in the editor, from the OpenGL renderer.*

***

The Vulkan renderer is on `main`. The last OpenGL version is commit [`ab4aa35`](https://github.com/AhmedYAbbas/Timefall/tree/ab4aa35b7ad5946150e01ee2487ad33624b1b8dc).

[Source on GitHub →](https://github.com/AhmedYAbbas/Timefall)
