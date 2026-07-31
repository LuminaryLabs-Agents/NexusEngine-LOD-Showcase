# Architecture

## System shape

NexusEngine LOD Showcase is a dependency-free static browser application. The checked-in delivery format separates a small bootstrap from a gzip-compressed application payload.

```text
Browser
  -> index.html bootstrap
    -> fetch payload/p0.txt ... payload/p5.txt
    -> concatenate Base64 chunks
    -> decode and gzip-decompress
    -> apply required city-control compatibility checks
    -> replace the document with the recovered application
      -> WebGL2 world stress test
      -> fidelity inspection
      -> local catalogue and optional GLB inputs
```

At revision `aea9eedfe3e542e8fce6fb42fccbece0561368a1`, the six payload chunks contain 42,596 Base64 characters and recover a 142,129-byte HTML application. The readable source-authoring pipeline that originally produced this payload is not included.

## Runtime application

The recovered application owns:

- sidebar controls for viewport, world composition, forest scale, LOD selection, and source inspection;
- WebGL2 shaders and render resources for instanced mesh and Gaussian representations;
- procedural terrain, fractal-tree, and radial-building generation;
- projected-size LOD selection with hysteresis, manual forcing, distance limits, and view-cone filtering;
- independent tree and building batches for five LOD tiers;
- a fixed-camera fidelity-inspection path with source, reduced-mesh, and Gaussian candidates;
- local catalogue, direct URL, and local-file GLB inputs; and
- live population, LOD, geometry, resolution, generation, rebatch, and frame-rate statistics.

See [LOD model](lod-model.md) for the implemented thresholds and representation hierarchy.

## Bootstrap boundary

`index.html` fetches exactly six numbered payload chunks. It catches fetch, Base64, decompression, and compatibility failures and writes a visible failure message. Before document replacement, it ensures lookups and validation exist for `worldMode`, `buildingCount`, `cityRings`, and `cityRingsValue`.

Treat `index.html` and every `payload/p<N>.txt` file as one release artifact. A chunk-count, ordering, or encoding mismatch prevents startup.

## Payload maintenance

`scripts/patch-showcase-ui.mjs` is a focused mutation utility. It reads an inline or chunked gzip payload, inserts missing city-control lookups and validation, verifies expected listeners, recompresses the application, and rewrites the payload. It is not a general source build system.

## Asset boundary

`assets/objaverse/catalog.json` declares the `nexusengine.objaverse-catalog/1` schema and currently contains only a generated procedural reference. No external GLB asset is checked in. The catalog describes future prepared assets as requiring license review and attribution.

## Deployment

`.github/workflows/pages.yml` uploads the entire repository root and deploys it to GitHub Pages on every push to `main` or by manual dispatch. Documentation-only default-branch changes therefore also create a Pages deployment.

## Unknowns

- The original readable source-authoring and payload-generation pipeline is not present.
- Supported browser versions and target-device performance budgets are not documented.
- The in-app fidelity gate is a fixed-camera proxy, not production certification.
