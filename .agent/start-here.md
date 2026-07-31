# Start Here

## What is implemented

This checkout is a static browser-based WebGL2 laboratory for comparing mesh and Gaussian LOD representations in generated forest, city, and mixed worlds. It requires WebGL2 and has no runtime package dependencies.

The application provides two modes:

- **World stress test:** generates instanced trees and/or buildings, applies distance and view-cone culling, selects five LOD levels automatically or manually, and reports live rendering statistics.
- **Fidelity inspection:** compares a source asset with a reduced-mesh or Gaussian candidate using selectable camera and comparison modes. Reported quality values are explicitly described in the UI as proxy metrics.

The five LOD levels are a high-detail mesh, a reduced mesh, and Gaussian high, medium, and low tiers. The current Gaussian tier counts shown by the UI are 416, 128, and 32 splats.

## Repository map

- `index.html` — static entry point and loader. It fetches `payload/p0.txt` through `payload/p5.txt`, joins and gzip-decompresses them, then writes the embedded application HTML into the document. It also verifies required city UI controls before startup.
- `payload/` — six encoded chunks containing the complete browser application: UI, WebGL2 shaders, generated world logic, LOD selection, asset loading, and rendering loop.
- `assets/objaverse/catalog.json` — local curated-asset manifest. It currently contains only the built-in procedural reference asset.
- `scripts/patch-showcase-ui.mjs` — maintenance script that reads the encoded application, verifies/inserts required city UI control lookups and listeners, then recompresses and writes the payload chunks.
- `.github/workflows/pages.yml` — publishes the repository root as a static Pages artifact on pushes to `main` and on manual dispatch.
- `README.md` — concise feature, control, and deployment overview.
- `docs/` — architecture, LOD model, operations, validation, and visual-identity guidance.
- `.agent/` — repository profile, durable memory, and documentation change history.

## Runtime behavior and controls

In world mode, the interface supports forest-only, city-only, and mixed generation; tree/building population controls; city rings; tree spacing; wind; viewport sizing; render scale; and a free-flight camera. The documented flight controls are click-to-capture mouse, `WASD`, `Q`/`E`, `Shift`, mouse wheel, and `R`.

The source/validation panel supports the procedural reference, entries in the local catalogue, a direct CORS-enabled GLB URL, or a local GLB upload. The browser-side GLB path derives reduced mesh and Gaussian candidates for inspection. Catalogue loading falls back to the procedural reference if its manifest is unavailable.

## Working conventions

The runnable application source is stored only in the compressed payload chunks, not as a separate checked-in HTML or JavaScript source file. Treat `index.html`, all six payload chunks, and `scripts/patch-showcase-ui.mjs` as one delivery format when assessing or changing application behavior.

Keep catalogue additions local, licensed, and attributed. The catalogue description states that prepared Objaverse-derived GLBs are to be added only after review and attribution.

## Current gaps and planned content

No prepared non-procedural GLB asset is present in this checkout; the catalogue contains only the procedural baseline. The asset catalogue describes reviewed, attributed GLB additions as future content, not as currently installed assets.

No package manifest, automated test configuration, readable source-authoring pipeline, supported-browser matrix, or performance baseline is present. Use `docs/validation.md` for the verified static-serving and browser-proof procedure.
