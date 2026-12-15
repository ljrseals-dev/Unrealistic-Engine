# Engineering conventions — Unrealistic Engine

**Status:** project contract proposed for new integration work; existing code has not yet been retrofitted or runtime-validated against every item.

## Baseline and ownership

- Primary runtime stays **C++17**, header-only on its current CPU path, with no required third-party runtime dependencies.
- Blender/Python and Node.js/glTF-Transform are authoring/processing tools outside the native runtime.
- C++20 workspaces stay separate until an explicit adapter or serialized interchange boundary is reviewed.
- Engine-owned types and APIs are the stable boundary. External library types must not leak through public engine interfaces without an ADR.

## Units

- Adopt SI: meters, seconds, kilograms; radians for angles.
- Existing source does not encode a universal unit system in its types. Existing animation examples use dimensionless/sample-scale values (for example, character dimensions around 1), so this is a forward contract, not a claim that all existing assets are already meters.
- Conversion from authored units must happen once at the asset-import boundary. Do not apply repeated per-system scale conversions.

## Coordinates and transforms

- Adopt a right-handed world coordinate system with **+Y up**, +X right, and +Z forward for the engine's world-space contract. Existing WalkerComponent and examples use +Y as up and commonly simulate in the XY plane with Z=0.
- glTF uses a right-handed coordinate system with +Y up and +Z forward; Blender authoring is Z-up. The Blender export preset/importer must own the single Blender-to-glTF axis conversion. The native importer must not apply a second conversion if the GLB is already in glTF coordinates.
- The current runtime has pa::Vec3 and pa::Quat, but no engine-wide matrix convention or general transform serialization contract is established in the inspected primary headers. Matrix storage/multiplication convention is therefore **UNDECIDED** until a matrix type is introduced and tests define it.
- Quaternion storage is scalar-first (w, x, y, z) in pa::Quat; multiplication is the Hamilton product as documented in include/pa/math.hpp.
- Triangle winding and front-face policy are **UNDECIDED** in the current software-renderer baseline. Define them together with the first mesh importer/rasterizer mesh contract; do not infer from glTF defaults alone.

## Color

- Store authored color textures as sRGB where the format supports it.
- Perform lighting, blending and physically meaningful math in linear space.
- Keep exactly one documented display/tonemapping conversion at the renderer output boundary.
- Existing ue::RenderPipeline performs bloom, exposure, ACES-style tone mapping and grading. Its exact input/output color-space assumptions must be captured by tests before claiming conformance to this policy.

## Time and simulation

- Simulation advances in fixed steps; rendering may run at variable rate.
- Existing eng::World defaults to fixedDt = 1/60 seconds and Tick(dt) accumulates elapsed time, runs whole steps, and caps substeps at maxSubSteps.
- Interpolation between previous/current simulation states is **not implemented by the current World API**. Do not claim smooth render interpolation until state snapshots and tests exist.
- Use seconds for all public time/delta values. Avoid mixing frames and seconds in APIs.

## Determinism

- Use explicit seeds for procedural/random-like generation. Existing procedural noise exposes seed arguments and FlockComponent uses an explicit seed.
- Preserve stable iteration order in simulation. Current actor/component containers are vectors; do not replace deterministic paths with unordered iteration without an explicit ordering layer.
- Do not use fast-math in deterministic simulation code. Disable floating-point contraction where cross-build reproducibility is a requirement (for GCC/Clang, -ffp-contract=off); this is not currently enforced by the root CMake configuration.
- Bit-identical floating-point output across different architectures/toolchains is **not guaranteed**. Determinism claims must name the platform/toolchain scope and compare state hashes in tests.

## Errors, logging and ownership

- The current core uses standard C++ value types, RAII containers, std::unique_ptr component ownership and exceptions/standard-library failures in some parsing and file paths. No project-wide Result/error-code abstraction exists in the primary runtime.
- Forward rule: use exceptions for programmer/configuration/file failures at current synchronous boundaries; do not silently swallow parse/import failures. At subsystem boundaries where failure is expected, introduce an engine-owned result type in a separate reviewed change rather than mixing conventions.
- Ownership: the World owns Actors; Actors own Components; references returned by Spawn/AddComponent are non-owning and remain valid only while the owning object remains alive. Resource ownership must be explicit and RAII-based.
- Logging convention is not yet centralized. Do not add a global logger dependency without an ADR.

## Naming and compatibility

- Preserve existing public namespaces: pa for procedural primitives, eng for the legacy world/runtime layer, and ue for engine rendering/pipeline facilities.
- Use snake_case for file names and existing lower-case include paths; preserve existing public symbol spelling for compatibility.
- New asset identifiers should be stable, explicit, and independent of display names.
- Any future scene/asset format must be versioned and reject unsupported required features loudly.

## Enforcement status

These conventions are documented. Only the behaviors explicitly identified as existing above are observed in source. SI unit enforcement, matrix layout, winding, render interpolation, floating-point compiler flags, color-space validation and cross-platform determinism tests remain implementation work.