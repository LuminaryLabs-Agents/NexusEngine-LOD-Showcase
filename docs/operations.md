# Operations

## Current implementation

This repository is a static browser application. The deployed root consists of `index.html`, the six compressed payload chunks in `payload/`, and supporting static files.

At startup, `index.html` fetches `payload/p0.txt` through `payload/p5.txt`, joins and gzip-decompresses their Base64 content, then writes the showcase application into the document. It also applies and validates the required city UI lookups before starting the application. A startup failure is shown in the page's error overlay.

The application requires WebGL2. It presents an error if a WebGL2 context cannot be created.

## Operating the showcase

Serve the repository root as a static site and open `index.html` through that site. The repository does not define a local development command or package manifest.

### World stress test

The default view is **World stress test**. It generates a forest, radial city, or both, then reports FPS, generated and visible populations, LOD distribution, Gaussian instance counts, estimated triangles, viewport resolution, and timing.

- Click the viewport to capture the pointer.
- Use `W`, `A`, `S`, and `D` to fly; `Q` and `E` move vertically.
- Hold `Shift` to boost movement.
- Use the mouse wheel to change field of view.
- Press `R` or use **Reset flight camera** to reset the camera.

Changing world mode, building count, city rings, tree count, or tree spacing queues a world rebuild. Changing wind updates the animation setting without rebuilding the world. LOD mode and base distance refresh LOD batches; manual LOD selection also limits visibility by the selected tier's manual radius.

### Fidelity inspection

Choose **Fidelity inspection** to compare a source mesh with a reduced mesh or Gaussian candidate. The available comparison modes are split view, source only, candidate only, and A/B flicker. Use the camera selector and mouse wheel to inspect the asset; `R` resets inspection zoom.

The stats panel reports silhouette, color, depth, and bounds proxies, then marks the selected candidate `PASS` or `REVIEW` against built-in thresholds. These are proxy metrics computed from a fixed camera and normalized bounds. The application explicitly advises using a prepared, licensed GLB for production validation.

## Asset inputs

`assets/objaverse/catalog.json` is the local catalogue manifest. It currently contains only the built-in procedural reference; no non-procedural catalogue GLB is installed.

The application also supports:

- A direct GLB URL. The request is made with CORS enabled.
- A user-selected local `.glb` file.

Imported files must be glTF 2.0 GLB containers with JSON and BIN chunks. The parser accepts triangle primitives and does not support sparse accessors. On import, the application normalizes the source mesh, derives a reduced mesh, and bakes high, medium, and low Gaussian representations before switching to inspection mode.

## Static deployment

`.github/workflows/pages.yml` deploys the repository root to GitHub Pages when `main` receives a push. It can also be started with `workflow_dispatch`. The workflow uploads `path: .` as the Pages artifact.

Because the application loads payload chunks and the catalogue by repository-relative URL, retain this layout in the deployed artifact:

```text
index.html
payload/p0.txt ... payload/p5.txt
assets/objaverse/catalog.json
```

## Maintenance constraint

`scripts/patch-showcase-ui.mjs` is a Node script that reads the loader and embedded payload, adds missing city UI lookups and validation when needed, verifies the required listeners, and writes the updated payload back. It is a targeted patching utility, not a documented general build pipeline.

When changing the encoded showcase application, keep the payload chunks and the loader's requested chunk indexes synchronized. A missing chunk, failed fetch, invalid Base64 data, decompression failure, or missing required UI control prevents startup.

## Status

- **Implemented:** static payload loader, WebGL2 world and inspection modes, procedural reference asset, local catalogue loading, direct/local GLB import, GitHub Pages workflow, and targeted city UI patch script.
- **Planned:** `assets/objaverse/catalog.json` states that prepared Objaverse-derived GLBs may be added after review and attribution.
- **Unknown:** supported browser/version matrix, local-serving command, release approval and rollback process, production asset-review procedure, and performance acceptance thresholds are not documented in the inspected files.
- **Historical notes:** this document makes no historical operational claims.
