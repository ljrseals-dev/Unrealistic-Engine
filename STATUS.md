# Implementation status

This ledger tracks evidence, not aspirations. TESTED is reserved for a named automated test that actually ran.

| Feature | Layer | Status | Evidence | Last verified | Notes |
|---|---|---|---|---|---|
| Primary C++17 baseline | Foundation | IMPLEMENTED | CMakeLists.txt, include/pa, include/eng, include/ue | 2026-12-15 source inspection | Header-only interface target; CPU/software-rendering path |
| Repository map | Governance | IMPLEMENTED | docs/REPO_MAP.md | 2026-12-15 source inspection | Six repositories, snapshot SHAs, build/test commands, header inventories and decisions |
| Engineering conventions | Governance | IMPLEMENTED | docs/CONVENTIONS.md | 2026-12-15 source inspection | Forward contract distinguished from behavior verified in current code |
| C++17 build/test CI workflow | Validation | IMPLEMENTED | .github/workflows/ci.yml | 2026-12-15 workflow source review | Ubuntu runner; configure, build and CTest; workflow execution NOT RUN in this session |
| Primary engine build | Validation | NOT RUN | cmake -S . -B build && cmake --build build | NOT RUN | Requires CI or local toolchain execution |
| Primary engine CTest | Validation | NOT RUN | ctest --test-dir build --output-on-failure | NOT RUN | No successful run ID/result available |
| Other repository builds/tests | Validation | NOT RUN | Commands in docs/REPO_MAP.md | NOT RUN | No cross-repository build was executed |
| Blender add-on | Authoring | IMPLEMENTED | jubilant-guide PR #1 merged | 2026-12-15 merge metadata | Blender fixture, extension package and round-trip still NOT RUN |
| GLB native importer | Interchange | PLANNED | — | — | No importer in primary tree |
| Asset spec / processing / manifest pipeline | Interchange | PLANNED | — | — | Must be built after M0 exit criteria |
| Native BVH, physics, skeletal animation | Runtime | PLANNED | — | — | No integration claim |
| Web preview | Web | PLANNED | — | — | Separate optional track |

## Handoff — M0

- Repository: ljrseals-dev/Unrealistic-Engine
- Base: main at 2e681694fe02553ec51041183618211410603604
- Working branch: build/m0-repo-map-conventions-ci
- Changes: repository map, conventions contract, C++17 GitHub Actions build/test workflow, status ledger.
- Verified: GitHub writes and source snapshots; repository metadata and source trees inspected.
- NOT RUN: local CMake configure/build, CTest, GitHub Actions workflow.
- Blocked: M0 cannot be marked passed until the new CI run completes successfully and any failures are fixed.
- Next: inspect the actual CI run and fix failures; then review the diff and request PR review. Do not start M1 before M0 exit criteria pass.