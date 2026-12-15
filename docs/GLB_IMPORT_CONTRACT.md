# Native GLB import contract — v0.1

**State:** contract proposal for M2a. This document defines the first native interchange boundary; it does not claim that a native importer exists.

## 1. Boundary and ownership

The supported pipeline is:

`Blender authoring → GLB 2.0 + asset.manifest.json → native C++17 import → engine-owned mesh data`

- The Blender add-on remains a separate Python authoring tool. It is not a runtime dependency.
- The native reader is C++17 and must use engine-owned data structures. No Blender, Python, Node.js, or glTF library types may leak into public engine APIs.
- The current engine is a header-only C++17 interface target with a standard-library-only CPU path. The first reader must preserve that property unless a separately reviewed dependency decision changes it.
- The importer is a file/asset boundary. It must not create Actors, Components, or mutate a World while parsing. Runtime instantiation is a separate operation after successful validation.
- Parsing is transactional: malformed or unsupported input returns a structured failure and exposes no partially imported asset.

## 2. Container and glTF profile

The first reader targets **binary glTF 2.0 (.glb)** only.

Required container rules:

- Validate the 12-byte GLB header: magic `glTF`, version `2`, and declared total length equal to the file length.
- Require a JSON chunk first. Accept one following BIN chunk. For this profile, reject unknown, duplicate, or out-of-order chunks rather than silently guessing.
- Validate chunk lengths, 4-byte alignment, and all arithmetic/ranges before reading or allocating.
- JSON must be valid UTF-8 JSON. The JSON chunk's permitted space padding is ignored.
- Accept at most one buffer, with no external `uri`; its byte length must fit the BIN chunk. Permit only the GLB BIN chunk's specified up-to-three padding bytes beyond the declared buffer length.
- External files, data URIs, network fetches, and URI resolution are not part of this runtime contract.

The importer must require `asset.version == "2.0"`. Unknown required extensions are a hard error. Optional extension payloads may be ignored only when they do not alter required geometry semantics. Draco, meshopt, and other compressed geometry are unsupported in this profile.

## 3. Initial geometry profile

M2b's first implementation target is static triangle meshes:

- Mesh primitives must use triangle mode (`4`; omitted mode has the glTF default of triangles).
- `POSITION` is required and must be a finite FLOAT (`5126`) VEC3 accessor.
- `NORMAL`, when present, must be FLOAT VEC3. `TEXCOORD_0`, when present, must be FLOAT VEC2.
- Indices, when present, must be an unsigned SCALAR accessor using UNSIGNED_BYTE (`5121`), UNSIGNED_SHORT (`5123`), or UNSIGNED_INT (`5125`). If omitted, vertices are consumed in sequential order.
- Every accessor, bufferView, buffer range, component count, stride, alignment, and index value must be validated. Reject sparse accessors in v1.
- Reject non-finite vertex attributes and indices outside the primitive's vertex range.
- Multiple primitives per mesh are represented as separate primitive records; do not silently concatenate material boundaries.
- Preserve source accessor values and primitive/material slot indices. Material and texture decoding/rendering are outside the first geometry reader.

Skinning, joints/weights, morph targets, animation playback, cameras, lights, and GPU-specific compression are not supported by the initial static-mesh reader. A file that requires one of these features to interpret its geometry must fail with an explicit unsupported-feature error; it must not be imported as if it were a faithful character asset.

## 4. Nodes and transforms

- Traverse the selected glTF scene and its root nodes; validate all indices and reject cycles or multiply-parented nodes in the selected scene graph.
- Preserve mesh instances separately from mesh definitions so one mesh may be instanced by multiple nodes.
- Accept node TRS transforms. Reject the `matrix` form in v1 until decomposition, shear handling, and round-trip tests are defined.
- glTF node quaternion order is `[x, y, z, w]`; engine `pa::Quat` storage is scalar-first `(w, x, y, z)`. The importer must explicitly reorder and normalize after validating finite, non-zero input.
- Engine `eng::Transform` already carries position, rotation, and scale. Do not bake node transforms into vertex positions and then apply them again at runtime.

## 5. Units and coordinate convention

- The engine forward contract in `docs/CONVENTIONS.md` is right-handed, +Y up, +X right, +Z forward, with SI units (meters).
- glTF uses a right-handed, +Y-up coordinate system and meters. The current Blender preset declares `export_yup=True`; the native importer must not apply a second axis conversion.
- The Blender add-on's current preset does not itself prove that every authored scene's unit scale is meters. Before character/environment budgets are treated as engine-verified, the exporter path must verify or normalize Blender scene unit scale and test a non-default unit-scale fixture.
- No implicit centimeters-to-meters or arbitrary scale conversion is permitted in the native reader.

## 6. Provenance sidecar

The Blender add-on writes `<asset>.manifest.json` with manifest schema `1`, an output filename, and a SHA-256 digest of the GLB.

- The manifest is a sidecar, not a GLB chunk.
- The future asset-package validation stage must bind the manifest output filename to the selected GLB and verify the digest before trusting provenance metadata.
- The initial geometry parser must not claim provenance verification until that check is implemented and tested.
- The manifest's validation status and asset-class budgets are metadata; they do not replace native GLB structural validation.

## 7. Failure and resource-safety requirements

The implementation must:

- Use checked integer arithmetic for every length, offset, count, stride, and allocation-size calculation.
- Enforce caller-configurable file, JSON, node, mesh, primitive, accessor, vertex, and index limits before allocation. Defaults must be documented and tested before release; no unbounded allocation based only on untrusted file values.
- Reject duplicate JSON object keys where they could create ambiguous interpretation.
- Reject malformed JSON, unsupported component/type combinations, invalid references, truncated chunks, out-of-range reads, non-finite values, and unsupported required extensions with actionable errors.
- Avoid network access and external process execution.
- Leave the destination asset unchanged on failure.

## 8. Acceptance tests for M2b

A native importer change is not complete until C++17 tests cover:

1. Valid minimal GLB with indexed and non-indexed triangle primitives.
2. Multiple primitives and multiple node instances.
3. Position, normal, UV, index, and node TRS preservation.
4. Quaternion component-order conversion and normalization.
5. Blender-produced GLB fixture import, with the fixture's source hash recorded.
6. Truncated header/chunks, wrong magic/version/length, malformed JSON, bad padding/alignment, and invalid buffer/accessor ranges.
7. NaN/Inf attributes, out-of-range indices, cycles, invalid node/accessor references, sparse accessors, skins, morph targets, and required compression extensions.
8. Import failure leaves no partially committed asset.
9. CMake C++17 build and CTest pass in GitHub Actions.

A parser-only test does not prove visual equivalence. Rendering, material/texture support, animation, collision, LOD, and engine-side round-trip remain separate acceptance gates.

## 9. Explicitly undecided

The following are not silently specified here: material/PBR conversion, texture decoding and color-space policy, tangent generation, normal-map handedness, triangle front-face policy in the software renderer, collision representation, LOD selection, animation/skeleton runtime representation, and final asset memory budgets. These require their own implementation and evidence.
