# AGENTS.md

TypeScript + Vite + MapLibre GL JS app. Entry point: `src/index.ts`.

## Before opening a PR

```bash
npm run lint       # Biome (lint + format)
npm run typecheck  # strict TypeScript
npm run build
```

## Things that are easy to get wrong

- **Data volume:** GeoPackage features are iterated with `for...of` and the PPKA CSV is streamed row by row — never materialize either into an array.
- **PPKA duplicates:** PPKA CSV rows before 2024 duplicate GeoPackage records (they carry the GeoPackage `UN_KEY` in `Original_Unfall_ID`) and must stay skipped.
- **Marker visibility:** each source has one GeoJSON source + circle layer; filtering is a `setFilter` expression over feature properties (`accidentType`, `severityType`, `year`), never per-marker toggling.
- **Styles:** `src/data/accident-styles.ts` is the single source of truth for accident/severity types, colors, and radii.
- **Local assets:** `vite.config.mjs` serves and emits the GeoPackage, its `sql-wasm.wasm`, `data/unfallatlas` (plus a generated `manifest.json`), and `data/ppka`. The app must work fully offline from `dist` — no CDN for WASM or data.
- **MapLibre worker:** `src/map/map.ts` imports the worker via Vite's `?worker&url`; MapLibre's default worker resolution breaks in the build.
- **No Node polyfills:** Node built-ins pulled in by `@ngageoint/geopackage` are aliased to an empty shim in `vite.config.mjs`; keep it that way.
- **Optional dependencies:** Biome, Rolldown, and esbuild ship platform binaries as optional packages — don't install with `--omit=optional`.

Update `README.md` when commands, requirements, or build/deploy behavior change.
