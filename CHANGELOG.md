# Changelog

This changelog begins from the current repository snapshot. No prior versioned release history is documented here.

## Current implementation (unversioned)

### Added

- A standalone browser-based WebGL2 laboratory for inspecting level-of-detail behavior in a generated world.
- Procedural forest and radial-city modes, with configurable tree count, building count, city rings, spacing, wind, viewport, and render scale.
- Five LOD representations for trees and buildings: high-detail mesh, reduced mesh, and high, medium, and low Gaussian tiers.
- Automatic projected-size LOD selection with hysteresis, manual LOD selection, distance and view-cone culling, and instanced rendering.
- A fidelity-inspection mode that compares a source mesh with a selected candidate representation, including split and A/B comparison modes.
- Local-file and direct CORS-enabled GLB loading for inspection, plus a built-in procedural reference asset.
- Live rendering and population statistics, including frame rate, visible instances, LOD counts, Gaussian instances, estimated triangles, and rebuild timings.
- A compressed-payload loader and `scripts/patch-showcase-ui.mjs` utility that ensure required city controls are present in the decoded showcase source.
- A GitHub Pages workflow that deploys the repository root on pushes to `main` and by manual dispatch.

## Historical notes

- Repository history records iterative world loading, city controls, projected-size selection, LOD hysteresis, mesh/Gaussian hierarchy alignment, and Objaverse-source inspection during July 2026.
- The README describes the browser application as a standalone showcase with no runtime dependencies.

## Planned and unknown

- `assets/objaverse/catalog.json` states that prepared Objaverse-derived GLB assets may be added after review and attribution. The current catalog contains only the built-in procedural reference entry.
- A release versioning scheme, release dates, migration guidance, deprecation policy, and breaking-change history are not documented in the inspected repository files.
