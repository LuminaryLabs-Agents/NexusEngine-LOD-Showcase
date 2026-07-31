# NexusEngine LOD Showcase

![NexusEngine LOD Showcase visual identity](docs/assets/brand/social-card.png)

A standalone browser-based WebGL2 laboratory for testing mesh and Gaussian level-of-detail (LOD) representations in generated forest and radial-city scenes. It also includes an asset-inspection mode for comparing a source mesh against a reduced mesh or derived Gaussian candidates.

[Open the live laboratory](https://luminarylabs-agents.github.io/NexusEngine-LOD-Showcase/) or use the local instructions below.

## What it includes

- Generated terrain, fractal trees, and building populations
- Forest, city, and mixed-world modes
- Configurable tree count (up to 100,000), building count (up to 50,000), city rings, tree spacing, and wind
- Five LOD levels: high mesh, reduced mesh, and high/medium/low Gaussian representations
- Automatic screen-space LOD selection with hysteresis, plus manual LOD forcing
- Free-flight navigation, adjustable viewport size/aspect/render scale, and live performance statistics
- Fidelity inspection with split, source-only, candidate-only, and A/B-flicker views
- Local GLB upload and direct CORS-enabled GLB loading for inspection

## Run locally

Serve the repository root with a static HTTP server, then open `index.html` through that server. Opening the file directly is not sufficient: the loader fetches `payload/p0.txt` through `payload/p5.txt` and `assets/objaverse/catalog.json`.

The browser must support WebGL2 and `DecompressionStream`.

## Controls

In world stress-test mode:

- Click the viewport to capture the pointer.
- `W`, `A`, `S`, `D` move; `Q` / `E` descend / ascend.
- Hold `Shift` to boost.
- Use the mouse to look and the wheel to adjust field of view.
- Press `R` or use **Reset flight camera** to reset the camera.

Use the sidebar to set world composition, rendering options, LOD behavior, and inspection settings.

## Asset inspection

The built-in procedural tree is the default inspection source. The local catalogue currently contains only that procedural reference. A curated GLB entry can be represented in `assets/objaverse/catalog.json`; the application can also inspect an uploaded GLB or a directly loaded CORS-enabled GLB URL.

Imported GLBs are normalized, reduced into a mesh LOD, and used to derive Gaussian candidates. The displayed fidelity metrics are explicitly proxy metrics based on normalized bounds and a fixed selected camera; they are not production-validation results.

## Repository layout

```text
index.html                         Loader for the application payload
payload/p0.txt … payload/p5.txt    Gzip-compressed application source, split for loading
scripts/patch-showcase-ui.mjs      Payload patch and verification utility for city UI controls
assets/objaverse/catalog.json      Local inspection-asset catalogue
.github/workflows/pages.yml        GitHub Pages deployment workflow
```

## Documentation

- [Documentation map](docs/README.md)
- [Architecture](docs/architecture.md)
- [LOD model](docs/lod-model.md)
- [Operations](docs/operations.md)
- [Validation](docs/validation.md)
- [Visual identity](docs/visual-identity.md)

## Deployment

The GitHub Actions workflow deploys the repository root to GitHub Pages on pushes to `main`, and can also be started manually.

## License

No repository license file is present. Distribution and reuse terms are not documented in this checkout.
