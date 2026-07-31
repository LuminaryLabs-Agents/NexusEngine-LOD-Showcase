# Contributing

## Repository shape

This repository is a standalone WebGL2 browser showcase with no runtime dependencies documented in the repository.

- `index.html` is the runtime loader. It fetches every `payload/p0.txt` through `payload/p5.txt`, joins and decompresses them, then writes the application document.
- The application code is therefore stored in the compressed payload chunks rather than as a separate checked-in source HTML file.
- `assets/objaverse/catalog.json` supplies the optional inspection-asset catalogue.
- `scripts/patch-showcase-ui.mjs` is a focused maintenance script for verifying and applying the city UI-control patch to the payload. It is not a general build system.

## Making changes

Keep the loader and payload coherent. A payload change must retain the six chunk files expected by `index.html`, and any loader change must continue to load and decompress those chunks successfully.

Preserve the standalone-browser design unless the change also updates the relevant documentation. The runtime directly uses browser APIs including WebGL2, `fetch`, `DecompressionStream`, and `ResizeObserver`.

Keep UI controls and their JavaScript lookups synchronized. The loader and maintenance script both validate the required city controls: `worldMode`, `buildingCount`, `cityRings`, and `cityRingsValue`.

## Catalogue assets

The catalogue currently contains the built-in procedural reference. The catalogue description permits prepared, reviewed Objaverse-derived GLBs to be added with attribution.

For a non-procedural catalogue entry, provide public-safe metadata that the application can use: a stable `id`, a human-readable `label`, a usable `uri`, license information, and attribution. Do not add private URLs, credentials, or unreviewed licensing claims.

The inspection importer supports glTF 2.0 GLB containers. Direct URLs are fetched with CORS enabled, so a catalogue asset must be accessible to the browser at runtime.

## Validation

There are no repository-local commands for serving, testing, linting, formatting, or dependency installation. Validate changes with a local static server of your choice, then check:

- The loader completes without a payload or UI-control error.
- The procedural reference works in both World stress test and Fidelity inspection modes.
- World composition controls rebuild the selected forest/city population.
- Inspection candidate, camera, and comparison controls update the view.
- If the catalogue changed, the entry loads and displays its license and attribution metadata.

## Deployment

`.github/workflows/pages.yml` deploys the repository root to GitHub Pages on pushes to `main` and supports manual workflow dispatch. Keep the root static-site layout compatible with that workflow.
