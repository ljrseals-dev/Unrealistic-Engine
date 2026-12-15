# Implementation status

This ledger tracks evidence, not aspirations. TESTED is reserved for a named automated test that actually ran.

| Feature | Layer | Status | Evidence | Last verified | Notes |
|---|---|---|---|---|---|
| Primary C++17 baseline | Foundation | IMPLEMENTED | `CMakeLists.txt`, `include/pa`, `include/eng`, `include/ue` | 2026-12-15 source inspection | Header-only interface target; standard-library-only CPU/software-rendering path |
| Repository map | Governance | IMPLEMENTED | `docs/REPO_MAP.md` | M0 merged | Six repository snapshots, header inventories, build/test commands, and integration decisions |
| Engineering conventions | Governance | IMPLEMENTED | `docs/CONVENTIONS.md` | M0 merged | Forward contract distinguished from behavior observed in source |
| C++17 build/test CI workflow | Validation | PASS | `.github/workflows/ci.yml`; run 49436360100 | 2026-12-15 | PR run completed successfully; configure, build, and CTest steps all passed |
| Primary engine local build | Validation | NOT RUN | `cmake -S . -B build && cmake --build build` | NOT RUN | CI performed configure/build; no local toolchain run is claimed |
| Primary engine local CTest | Validation | NOT RUN | `ctest --test-dir build --output-on-failure` | NOT RUN | CTest passed in GitHub Actions run 49436360100; no local CTest run is claimed |
| Other repository builds/tests | Validation | NOT RUN | Commands in `docs/REPO_MAP.md` | NOT RUN | No cross-repository build was executed |
| Blender authoring add-on | Authoring | VERIFIED | `ljrseals-dev/jubilant-guide` PRs #4 and #5 | CI runs 49439069782, 49439069749, 49439919798 | Blender 4.2.23 smoke export and Blender-side GLB round-trip passed in the separate add-on repository |
| GLB native import contract | Interchange | CONTRACTED | `docs/GLB_IMPORT_CONTRACT.md` | M2a source review | Contract only; no native parser or asset conversion is implemented |
| GLB native importer | Interchange | PLANNED | — | — | M2b implementation and C++17 tests remain |
| Manifest/provenance verification in engine | Interchange | PLANNED | Blender sidecar schema 1 in `jubilant-guide` | NOT RUN | Native SHA-256 and manifest binding are not implemented |
| Asset spec / processing / manifest pipeline | Interchange | PLANNED | `jubilant-guide/docs/ASSET_SPEC.md` | NOT RUN | Starter budgets are not engine-verified |
| Native rendering of imported meshes | Rendering | PLANNED | — | NOT RUN | Existing Canvas is a software 2D renderer; imported mesh rendering is not implemented |
| Native BVH, physics, skeletal animation | Runtime | PLANNED | — | NOT RUN | No integration claim |
| Web preview | Web | PLANNED | — | NOT RUN | Separate optional track |

## M0 handoff — complete

- Repository: `ljrseals-dev/Unrealistic-Engine`.
- Base: `main` at `2e681694fe02553ec51041183618211410603604`.
- Working branch: `build/m0-repo-map-conventions-ci`.
- PR: [#1](https://github.com/ljrseals-dev/Unrealistic-Engine/pull/1), squash-merged.
- Merge commit: `f998eebfcfbbc1d58fc279d672e3f2507ca4f0c7`.
- PR CI run `49436360100`: PASS. Configure, build, and CTest jobs all completed successfully.
- An earlier push run `49436342860` was cancelled; the later PR run above is the successful final-head verification.
- Local CMake configure/build and local CTest: NOT RUN.
- The M0 diff was reviewed before merge. No engine runtime source or third-party dependency was changed.

## M2a handoff — native GLB contract

- Repository: `ljrseals-dev/Unrealistic-Engine`.
- Base commit: `f998eebfcfbbc1d58fc279d672e3f2507ca4f0c7` (M0 merge on `main`).
- Working branch: `build/m2a-glb-import-contract`.
- Added `docs/GLB_IMPORT_CONTRACT.md`: GLB 2.0 container profile, static triangle geometry, accessors/buffer bounds, node TRS, coordinate/units rules, provenance boundary, failure requirements, and acceptance tests.
- Updated README to link the contract and explicitly distinguish Blender-side round-trip from native import.
- This milestone defines the boundary only. Native parser, C++ tests, Blender-produced fixture import, engine rendering, and visual equivalence are NOT RUN / NOT IMPLEMENTED.
- Key open compatibility gate: the Blender add-on preset sets `export_yup=True`, but the authoring path has not yet proven meter-scale normalization for arbitrary Blender scene unit settings. The importer must not guess or apply an extra axis conversion.
- Next: implement the M2b C++17 static-mesh GLB reader against this contract, with bounded parsing and synthetic malformed-input tests; then add a Blender-produced fixture and run CMake/CTest CI.
