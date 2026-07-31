# Validation

Use direct structural checks plus a served browser proof. The repository has no package manifest or automated test suite, so no single command proves the complete application.

## Structural checks

```bash
node --check scripts/patch-showcase-ui.mjs
python3 -m json.tool assets/objaverse/catalog.json >/dev/null
test "$(find payload -type f -name 'p*.txt' -size +0c | wc -l | tr -d ' ')" = "6"
```

Confirm that `index.html` still requests the same six chunk indexes. Do not run `scripts/patch-showcase-ui.mjs` as a passive check: it is designed to rewrite the payload.

## Local browser proof

Serve the repository root rather than opening `index.html` through `file://`:

```bash
python3 -m http.server 8000
```

Then open `http://127.0.0.1:8000/` in a WebGL2-capable browser and verify:

1. The loader is replaced by the World LOD Laboratory interface.
2. The canvas renders generated geometry without a loader or WebGL2 failure.
3. World mode, tree/building populations, city rings, and render scale update the scene or reported state.
4. Automatic and forced LOD modes change the reported LOD distribution.
5. Fidelity inspection can compare the procedural source against reduced-mesh and Gaussian candidates.
6. The console contains no application error attributable to the change.

At 1280x720 on 2026-07-31, the public site loaded the application and rendered the world at revision `aea9eedfe3e542e8fce6fb42fccbece0561368a1`. The observed console error was a missing site-level `/favicon.ico`; the default camera also began very close to building geometry. These are retained runtime observations, not documentation failures.

## Deployment proof

Every push to `main` triggers `.github/workflows/pages.yml`. After integration:

- require a successful Pages workflow for the merged commit;
- verify the public URL returns the updated default-branch application;
- repeat the browser proof against the public URL; and
- distinguish workflow success from visual/runtime acceptance.

## Fidelity boundary

The inspection panel reports silhouette, color, normalized-depth, and bounds proxies from fixed views. A `PASS` is evidence only for those implemented thresholds; it is not a production asset-quality, licensing, or performance approval.
