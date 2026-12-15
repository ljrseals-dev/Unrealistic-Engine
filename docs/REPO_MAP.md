# Repository map — Unrealistic Engine ecosystem

**Snapshot date:** 2026-12-15  
**Primary repository:** ljrseals-dev/Unrealistic-Engine

## Decisions

- **Primary runtime:** Unrealistic-Engine, C++17, header-only interface target, CPU/software-rendering path.
- **C++20 workspaces:** game-engine-docs and System-G remain separate. No silent standard upgrade, source merge, or ABI assumption.
- **Reusable procedural code:** procedural-anim remains an independently maintained C++17 toolkit. The primary engine already carries corresponding pa/ headers; changes must be reconciled deliberately rather than copied wholesale.
- **Expanded C++17 candidate:** game-engine-files is a richer C++17 snapshot. Treat it as a migration/reference candidate, not a replacement until a file-level diff, API compatibility review, license review, and test run are recorded.
- **Authoring add-on:** jubilant-guide is a separate Blender Python authoring tool. It is not a C++ runtime dependency. Its PR #1 was merged at 449693fc2963454873c8c52a5e6f490699c7023c; Blender runtime acceptance remains separate.
- **Catalog:** game-engine-file-links is documentation and binary demo packaging only; it has no root CMake project.

## Repository snapshots

All repositories below were inspected on main. Commit IDs are immutable snapshot identifiers, not a promise that main has not advanced since this map was written.

### 1. Unrealistic-Engine — primary runtime

- URL: https://github.com/ljrseals-dev/Unrealistic-Engine
- Branch / commit: main / 2e681694fe02553ec51041183618211410603604
- Language: C++17; CMake 3.14+; header-only ue interface target.
- Purpose: procedural animation primitives, World/Actor/Component runtime, software Canvas/GIF renderer, flat-text scene loader, HDR/bloom/ACES/color-grading pipeline.
- Build: cmake -S . -B build && cmake --build build
- Tests: ctest --test-dir build --output-on-failure (CMake currently registers three C++ test executables when present, plus several example smoke tests).
- Public headers (22):
  - include/eng/{canvas,components,core,eng,engine,gif,scene}.hpp
  - include/pa/{boids,cartoon,chain,foot,ik,math,noise,pa,spring}.hpp
  - include/ue/{bloom,coefficients,color_grading,render_pipeline,tonemap,ue}.hpp
- Overlap: shares pa/ procedural headers and eng/ runtime/renderer headers with procedural-anim and legacy copies in other repositories; overlaps in broader scope with game-engine-files and C++20 workspaces.
- Decision: **PRIMARY**. Preserve C++17 and existing software renderer. No engine feature import until its source, dependencies, and tests are reviewed.

### 2. game-engine-files — expanded C++17 candidate

- URL: https://github.com/ljrseals-dev/game-engine-files
- Branch / commit: main / 18858d28ba515d54698c95c0ce079a1b48d6478b
- Language: C++17; CMake 3.14+; header-only ue interface target.
- Purpose: expanded runtime prototype with lifecycle, input, physics, animation, graphics, resources, editor, optional audio, demos and validation notes.
- Build: cmake -S . -B build && cmake --build build
- Tests: ctest --test-dir build --output-on-failure (CMake lists 14 unit/integration test executables plus example and output-validation targets).
- Public headers (63):
  - include/animation/{animation,character,procedural,skeletal_model}.hpp
  - include/audio/{engine_audio,midi,synth}.hpp
  - include/core/{configuration,logging,math,result,time,types}.hpp
  - include/editor/editor.hpp
  - include/eng/{canvas,components,core,eng,engine,gif,scene}.hpp
  - include/graphics/{camera,framebuffer,image_io,materials,primitives,render_device,render_queue,renderer,viewport}.hpp
  - include/input/{action_map,input,input_state}.hpp
  - include/pa/{boids,cartoon,chain,foot,ik,math,noise,pa,spring}.hpp
  - include/physics/{collision,components,constraints,physics_world,rigid_body,spatial_hash}.hpp
  - include/pipeline/{exposure,hdr,lut}.hpp
  - include/resources/resource_manager.hpp
  - include/runtime/{application,engine,lifecycle,scheduler}.hpp
  - include/scene/scene.hpp
  - include/ue/{bloom,coefficients,color_grading,render_pipeline,tonemap,ue}.hpp
  - Also present: examples/demo_util.hpp, tests/test_audio_soundfont.hpp, tests/test_util.hpp, and vendored third_party/tinysoundfont/tsf.h (not engine public API).
- Overlap: contains the primary engine's eng/, pa/, and ue/ header families plus expanded modules.
- Decision: **REFERENCE / MIGRATION CANDIDATE**. Do not merge wholesale. Review module diffs and vendored dependency/license obligations first.

### 3. game-engine-docs — modular C++20 workspace

- URL: https://github.com/ljrseals-dev/game-engine-docs
- Branch / commit: main / 9e4d977da4736e9a0091427f60205bfacd1d9abc
- Language: C++20; CMake 3.20+ (CMake Presets require 3.21+).
- Purpose: modular engine foundation: core, ECS, RHI, renderer, physics, assets, editor and sprites; documented headless deterministic development path and Null RHI.
- Build: cmake -S . -B build -DENGINE_BUILD_TESTS=ON -DENGINE_BUILD_SAMPLES=ON && cmake --build build
- Tests: ctest --test-dir build --output-on-failure
- Public headers (15):
  - engine-assets/include/engine/assets/assets.hpp
  - engine-core/include/engine/core/{allocator,clock,job_system,math}.hpp
  - engine-ecs/include/engine/ecs/{entity,registry,transform}.hpp
  - engine-editor/include/engine/editor/editor.hpp
  - engine-physics/include/engine/physics/{environment_solvers,physics,snow}.hpp
  - engine-renderer/include/engine/renderer/renderer.hpp
  - engine-rhi/include/engine/rhi/rhi.hpp
  - engine-sprites/include/engine/sprites/sprite.hpp
- Overlap: engine core, ECS, renderer, physics, assets, animation and sprites are conceptually overlapping domains; it is a separate C++20 implementation with a Null rendering backend, not the primary C++17 software renderer.
- Decision: **SEPARATE**. If needed, integrate through a documented data/protocol boundary or a separately built adapter. Do not change the primary standard to C++20 to consume it.

### 4. procedural-anim — reusable procedural animation toolkit

- URL: https://github.com/ljrseals-dev/procedural-anim
- Branch / commit: main / c505f020be7bbcd29d443888901a748419f34be2
- Language: C++17; CMake 3.14+; header-only pa interface target.
- Purpose: engine-agnostic procedural math, IK, foot placement, springs, seeded noise, Verlet chains, cartoon motion and boids; also retains an eng/ sample runtime and software renderer.
- Build: cmake -S . -B build && cmake --build build
- Tests: ctest --test-dir build --output-on-failure (three C++ test executables and five example smoke tests are declared).
- Public headers (15): include/pa/{boids,cartoon,chain,foot,ik,math,noise,pa,spring}.hpp and include/eng/{canvas,components,core,eng,engine,gif}.hpp.
- Overlap: pa/ headers are directly shared in name and purpose with the primary engine; eng/ is a sample runtime overlap.
- Decision: **DEPENDENCY / UPSTREAM REFERENCE**. Keep its primitives reusable; reconcile duplicated headers and provenance when changing either copy.

### 5. System-G World Building — modular C++20 workspace

- URL: https://github.com/ljrseals-dev/System-G-World-Building-Procedural-Generation-Implemented-in-this-increment---Determinist
- Branch / commit: main / 9354c8e0cb51e47739e769421138d9123a35cf91
- Language: C++20; CMake 3.20+; modular engine workspace.
- Purpose: expands the C++20 workspace with world generation, cinema, MCP, animation, postprocess, variables, audio and other modules.
- Build: cmake -S . -B build -DENGINE_BUILD_TESTS=ON -DENGINE_BUILD_SAMPLES=ON && cmake --build build
- Tests: ctest --test-dir build --output-on-failure
- Public headers (63): modern module headers under engine-*/include/engine/*; legacy procedural/engine/postprocess headers under engine-animation/legacy/include, engine-postprocess/legacy/include, engine-sprites/legacy/include, and legacy/Unrealistic-Engine/include. Modern API families include core, ECS, RHI, renderer, assets, physics, animation, world, cinema, audio, MCP, postprocess, sprites, variables and editor.
- Overlap: broad overlap with both the C++17 runtime and game-engine-docs; includes a legacy Unrealistic Engine snapshot, not proof that its modules are ABI/API compatible with current primary main.
- Decision: **SEPARATE**. World-generation concepts may be adapted later through a C++17-compatible interface or serialized data contract. Do not transplant C++20 modules into the primary runtime.

### 6. game-engine-file-links — catalog and packaged demos

- URL: https://github.com/ljrseals-dev/game-engine-file-links
- Branch / commit: main / 477f6538887cf8067311eff0d07da9a90dbfa63b
- Language/build: documentation, images and ZIP artifacts; no root CMakeLists.txt, no public C++ header tree, no test suite.
- Purpose: curated engine links, demo archives, reference imagery and project notes.
- Build: **not applicable**.
- Tests: **not applicable**; link health/count verification is a separate catalog task.
- Public headers: none.
- Overlap: points to engine repositories and contains packaged snapshots; archive contents are not automatically authoritative source.
- Decision: **CATALOG ONLY**. A link or ZIP is not integration evidence.

## Cross-repository integration boundary

The canonical interchange direction is:

Blender add-on → GLB + provenance manifest → validated processing → native C++17 importer → engine-owned asset types

The importer does not yet exist in the primary repository. Node.js tooling stays in the asset-processing stage; it does not run inside the C++ runtime. C++20 workspaces remain separate. Compression extensions remain disabled for native output until their decoders are implemented and tested.

## Verification state

- Repository metadata, README, root CMake configuration, recursive file trees and license files were inspected through GitHub.
- Build commands above were derived from the checked-in CMake/README configuration.
- Build/test commands for all six repositories: **NOT RUN in this mapping change**.
- Branch protections and required-check settings: **NOT VERIFIED**.
- License text was inspected for the repositories; third-party files and archive contents have not been exhaustively audited.