# AGENTS.md

Read `.agent/start-here.md`, `.agent/repository-profile.md`, `.agent/memory.md`, and the relevant file under `docs/` before making changes. Keep durable decisions in `.agent/memory.md` and append validated documentation changes to `.agent/change-log.md`.

## Repository scope

This repository is a standalone static browser application for interactive WebGL2 world and LOD comparison. It has no runtime package dependency declared in the inspected files.

## Layout

- `index.html` is the lightweight bootstrap page. It fetches and decompresses the application before replacing the document.
- `payload/p0.txt` through `payload/p5.txt` are ordered base64-encoded gzip payload chunks containing the main application HTML, CSS, shaders, and JavaScript.
- `scripts/patch-showcase-ui.mjs` patches required city UI lookups into the compressed application and rewrites its payload chunks.
- `assets/objaverse/catalog.json` is the asset metadata catalogue. It currently contains the built-in procedural reference only.
- `.github/workflows/pages.yml` publishes the repository root to GitHub Pages on pushes to `main` and by manual dispatch.

## Implementation conventions

- Treat the payload chunks as one ordered artifact: preserve their numeric sequence and the loader contract in `index.html`.
- Keep bootstrap-time UI compatibility checks in `index.html` aligned with UI lookups inside the payload. The patch script performs the same class of update for the stored payload.
- The application requires WebGL2 and reports initialization/runtime failures in its UI.
- The world view supports generated forest and radial-city populations, distance-based or forced LODs, and flight controls. The inspection view compares a source mesh with a reduced mesh or Gaussian candidate using proxy quality metrics.
- Imported GLBs can come from a direct URL or local file. Preserve the existing source, license, and attribution metadata flow; catalogue additions should include reviewed metadata and attribution.

## Validation

No repository-local package build, test, lint, or formatting command is defined. Follow `docs/validation.md`: validate structured files and script syntax, serve the repository root, inspect the live browser behavior and console, and verify the Pages workflow after a default-branch merge.

Do not treat the in-app fidelity proxy as production asset certification. Do not claim that public visibility grants reuse permission; no license is currently detected.

## Deployment

The Pages workflow uploads the repository root as the static site artifact. Keep application files deployable from the repository root unless the workflow is updated in the same change.
