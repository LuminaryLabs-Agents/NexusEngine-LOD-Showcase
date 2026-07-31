# LOD Model

## Scope

The world stress test selects one of five representations for each generated tree and building. The same level numbering, selection service, batching model, and manual override apply to both asset types.

| Level | Representation | Gaussian splats |
| --- | --- | ---: |
| LOD0 | High-detail mesh | - |
| LOD1 | Reduced mesh | - |
| LOD2 | Gaussian high | 416 |
| LOD3 | Gaussian medium | 128 |
| LOD4 | Gaussian low | 32 |

The application code is stored as a compressed payload and loaded by `index.html` from `payload/p0.txt` through `payload/p5.txt`.

## Asset representations

### Trees

The built-in tree starts from a deterministic six-level fractal structure. LOD0 uses its full mesh. LOD1 retains all leaves while removing the terminal branch level and uses lower mesh tessellation.

Tree Gaussian high is built from 96 importance-ranked bark candidates plus 320 spatially distributed leaf candidates. Medium and low levels are produced by merging the preceding Gaussian level to their target counts. The merge process keeps material groups separate, seeds clusters from extrema and farthest points, then performs four center updates before producing merged splats.

### Buildings

LOD0 uses five procedural volumes: base, middle, upper, antenna, and trim. LOD1 retains base, middle, and upper only. Gaussian building levels are generated from procedural surface splats, then reduced to the same 416, 128, and 32-splat targets used by trees.

## Automatic selection

`LOD mode` defaults to **Automatic distance LOD**, but the implemented selector uses projected pixel height rather than raw distance alone:

```text
projectedPixels = worldHeight * projectionScale / max(0.1, distance)
projectionScale = canvasHeight / (2 * tan(FOV / 2))
```

The `Base distance` control scales the pixel thresholds by `34 / max(8, baseDistance)`. The default base distance is 34 m. Increasing it lowers the thresholds, allowing a higher-detail level to remain selected at a smaller projected size.

Base thresholds are:

| Asset | LOD0/1 | LOD1/2 | LOD2/3 | LOD3/4 |
| --- | ---: | ---: | ---: | ---: |
| Tree | 220 px | 90 px | 35 px | 12 px |
| Building | 300 px | 130 px | 48 px | 16 px |

Newly considered instances select the first level whose threshold they exceed. Later changes use 14% hysteresis: an instance moves to a lower-detail level below 86% of its current threshold and returns to a higher-detail level above 114% of the preceding threshold.

## Manual selection and visibility

Selecting a fixed LOD forces that representation for visible instances. Manual modes additionally apply per-level radii of 2.5x, 6x, 18x, 40x, and unbounded Base distance for LOD0 through LOD4. All modes still apply the world far clip.

Before batching, trees and buildings are filtered by:

- Dynamic far clip: `max(1400, worldSize * 1.18)`.
- A horizontal view cone after the first `Base distance * 3` units: instances more than 82 degrees from the horizontal camera-forward direction are discarded.

Batches refresh immediately after a relevant control change. Otherwise, refresh is limited to at most once per 140 ms and requires camera movement greater than 4 units or yaw/pitch changes greater than 0.055/0.075 radians.

## Rendering and observability

Each level has its own instance batch. Mesh levels use instanced mesh draws. Gaussian levels render one two-triangle camera-oriented quad per splat, with alpha blending and depth writes disabled while Gaussian levels are drawn. The frame renders lower-detail Gaussian levels before higher-detail Gaussian levels.

The world statistics panel reports visible trees and buildings, instance counts per LOD, total Gaussian instances, estimated triangles, viewport and internal resolution, generation time, and LOD rebatch time.

## Fidelity inspection

Fidelity inspection compares the high mesh source with a reduced-mesh or Gaussian candidate from fixed camera views. It supports split, source-only, candidate-only, and alternating A/B views. A 96x96 proxy raster computes silhouette IoU, color similarity, shared-pixel depth error, and bounds error.

The displayed pass gate uses candidate-specific thresholds:

| Candidate | Silhouette IoU | Color similarity | Depth error |
| --- | ---: | ---: | ---: |
| Reduced mesh | >= 0.94 | >= 0.90 | <= 0.03 |
| Gaussian high | >= 0.97 | >= 0.94 | <= 0.015 |
| Gaussian medium | >= 0.93 | >= 0.88 | <= 0.03 |
| Gaussian low | >= 0.86 | >= 0.78 | <= 0.06 |

These are implementation-level proxy checks, not a production-quality certification.

## Not established

The repository does not establish target-device performance budgets, a production asset conversion pipeline, or acceptance criteria beyond the in-app proxy gate.
