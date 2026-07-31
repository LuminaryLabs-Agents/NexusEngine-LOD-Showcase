# Visual Identity

The image pack represents the showcase's actual near-to-far LOD progression:

```text
detailed tree and building
  -> reduced faceted forms
    -> instanced world bands
      -> sparse Gaussian-like points
```

The nested tree mark combines a high-detail central silhouette, simplified outer canopies, and a dotted final tier. Forest green represents world geometry, mint represents reduction and transition, amber highlights fidelity boundaries, and warm paper tones keep the identity technical without using a science-fiction visual language.

## Assets

All reusable files live under `docs/assets/brand/`. Use `logo-transparent.png` for general placement, fixed-size PNGs for common UI or profile surfaces, `logo-mask.svg` for recoloring, `cover-1280x640.png` for documentation headers, and `social-card.png` for link previews.

Do not crop the tree, buildings, measuring arc, or distant point field. Preserve sufficient contrast around the dotted outer mark, and provide text alternatives that describe the transition from detailed geometry to simplified and Gaussian representations.

## Regeneration

The deterministic packaging settings, dimensions, hashes, source references, and tool versions are recorded in `docs/assets/brand/manifest.json`. The original generated sources are retained in the pack so derived assets can be rebuilt without inventing a different visual metaphor.
