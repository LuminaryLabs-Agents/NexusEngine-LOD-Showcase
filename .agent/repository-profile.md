# Repository Profile

## Identity

- Repository: `LuminaryLabs-Agents/NexusEngine-LOD-Showcase`
- Default branch: `main`
- Application type: standalone static WebGL2 laboratory
- Public surface: <https://luminarylabs-agents.github.io/NexusEngine-LOD-Showcase/>
- Package/build manifest: none
- Detected license: none

## Purpose

The repository demonstrates and inspects world-scale level-of-detail behavior across procedural tree and building meshes, three Gaussian tiers, culling, instancing, and fidelity comparisons. It is a technical showcase, not the NexusEngine runtime or a general asset registry.

## Delivery shape

- `index.html` loads six ordered Base64/gzip chunks from `payload/`.
- The recovered application contains the UI, shaders, generation, LOD, batching, inspection, GLB import, and rendering logic.
- `scripts/patch-showcase-ui.mjs` is a targeted payload mutation utility, not a general build pipeline.
- `assets/objaverse/catalog.json` currently lists only the built-in procedural reference.
- `.github/workflows/pages.yml` deploys the repository root on every push to `main`.

## Working boundaries

- Keep loader and payload chunk contracts synchronized.
- Preserve source, license, and attribution metadata for any catalog entry.
- Treat fidelity scores as proxy evidence only.
- Do not claim reuse permission while no license is detected.
- Validate through a static server and browser, then prove the matching Pages deployment.

## Current evidence

Revision `aea9eedfe3e542e8fce6fb42fccbece0561368a1` had one remote branch, no open PR, a successful matching Pages workflow, six nonempty payload chunks, and a working public WebGL2 view when inspected on 2026-07-31.

## Known gaps

- No readable source-authoring or payload-generation pipeline is checked in.
- No automated test suite, browser support matrix, version policy, or benchmark baseline is documented.
- The public page requests a missing favicon and its default camera can begin close to generated geometry.
