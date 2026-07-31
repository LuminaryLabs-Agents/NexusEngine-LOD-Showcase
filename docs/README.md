# World LOD Laboratory

A static WebGL2 browser laboratory for exercising mesh and Gaussian-splat level-of-detail (LOD) representations in a generated forest and radial-city world. It also provides a fixed-camera inspection view for comparing a source mesh with a reduced mesh or Gaussian candidate.

[Open the live laboratory](https://luminarylabs-agents.github.io/NexusEngine-LOD-Showcase/)

## Documentation map

- [Architecture](architecture.md) — loader, compressed application, runtime responsibilities, and deployment boundary.
- [LOD model](lod-model.md) — representations, projected-size selection, hysteresis, culling, and proxy gates.
- [Operations](operations.md) — controls, asset inputs, maintenance constraints, and deployment.
- [Validation](validation.md) — structural, browser, and post-merge Pages proof.
- [Visual identity](visual-identity.md) — image meanings, asset use, accessibility, and regeneration evidence.

## Run the application

Host the repository root as a static site, preserving the relative layout of `index.html`, `payload/`, and `assets/`. `index.html` loads and decompresses the application from `payload/p0.txt` through `payload/p5.txt` at runtime.

The application requires a browser with WebGL2 and `DecompressionStream` support. No package manifest or build configuration is present in this repository.

A GitHub Pages workflow in `.github/workflows/pages.yml` uploads the repository root when `main` receives a push, and can also be started manually.

## Use the laboratory

### World stress test

The default view generates terrain plus tree and building populations. Configure world mode, tree count and spacing, building count, city rings, wind, viewport size, and render scale from the sidebar.

LOD can run automatically or be forced to one of five representations:

- LOD0: high fractal mesh
- LOD1: reduced mesh
- LOD2: Gaussian high
- LOD3: Gaussian medium
- LOD4: Gaussian low

Automatic selection uses projected size with hysteresis. The renderer batches instances by LOD and applies distance and view-cone culling. Live statistics report population, visible instances, LOD distribution, Gaussian instance counts, estimated triangles, resolution, generation time, rebatch time, and FPS.

Click the viewport to capture the pointer. Use `W`, `A`, `S`, `D` to fly, `Q`/`E` to descend or ascend, `Shift` to boost, the mouse wheel to change FOV, and `R` to reset the camera.

### Fidelity inspection

Switch **View mode** to **Fidelity inspection** to compare the source mesh with a selected reduced-mesh or Gaussian candidate. The view supports fixed camera positions and split, source-only, candidate-only, and A/B flicker comparisons.

The displayed silhouette, color, depth, and bounds metrics are proxy measurements computed from normalized bounds and a fixed camera. The in-app quality gate is therefore a review aid, not production validation.

## Asset sources

The built-in procedural reference is the only current catalogue asset in `assets/objaverse/catalog.json`. The catalogue describes adding prepared GLB assets only after license review and attribution; no additional GLB asset is currently included.

Inspection mode can also load a local GLB file or a direct GLB URL. The implemented importer accepts glTF 2.0 GLB containers with triangle primitives. Sparse accessors are not supported. Direct URLs must be fetchable by the browser, including any referenced texture resources.

Imported meshes are normalized for inspection, reduced for the mesh candidate, and used to derive a three-tier Gaussian hierarchy.

## Repository layout

- `index.html` — static loader and application bootstrap.
- `payload/` — compressed application payload loaded by `index.html`.
- `assets/objaverse/catalog.json` — local curated-asset catalogue manifest.
- `scripts/patch-showcase-ui.mjs` — Node utility that patches and rewrites the compressed payload's city UI control lookups.
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow.
