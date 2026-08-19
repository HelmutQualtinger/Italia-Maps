# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single self-contained HTML page (`index.html`) showing an interactive choropleth map of
Italy's 107 provinces, with a toggle between three metrics: average income, life expectancy
at birth, and total fertility rate. There is no build step, no server-side code, and no
package.json — the page is opened directly in a browser or served as a static file.

## Running / previewing

There is no build or test command. To preview locally:

```bash
python3 -m http.server 8731
# open http://localhost:8731/index.html
```

(`file://` URLs work for a plain double-click open, but some browser extensions/tools can't
navigate to `file://`, so prefer a local server when using browser automation.)

## Architecture

Everything lives in `index.html`: CSS in a `<style>` block, then a `<script>` block that
defines `MAP_DATA` (province boundaries + per-province stats) inline as a JSON literal,
followed by the rendering/interaction logic. There is no framework, no build tool, and no
external CDN dependency — SVG province shapes are pre-projected into `path` d-strings at data
-prep time (see below), not computed in the browser.

Key JS pieces in `index.html`:
- `METRICS` — config object (one entry per toggle-able metric: `income`, `lifeExpectancy`,
  `fertility`) holding the field name, formatter, and unit label. Adding a fourth metric means
  adding an entry here plus the matching field on every feature in `MAP_DATA`.
- `RAMP` / `rampColor()` — the sequential blue color scale (light→dark) shared by all metrics.
- `paint()` — recomputes stats for the active metric and repaints province fills, legend,
  stat cards, and the rank list. Called on every metric/view toggle.
- `currentView` (`'value'` vs `'rank'`) — switches coloring between raw value and percentile
  rank, independent of which metric is selected.

### Data files (source data, not read by `index.html` at runtime)

`index.html` is fully self-contained — the JSON files below are kept as human-readable source
data and provenance, but the page does not fetch them:

- `map_data.json` — the full dataset embedded in `index.html` (province SVG paths + all three
  metrics per province). This is what actually gets inlined into the page.
- `income_by_province.json`, `life_expectancy_by_province.json`, `fertility_by_province.json` —
  one metric each, keyed by province sigla (e.g. `"MI"`, `"TO"`), as pulled from source.

### Data provenance

- **Income**: MEF (Ministero dell'Economia e delle Finanze) — "Redditi e principali variabili
  IRPEF su base comunale", tax year 2022, aggregated per province (total income ÷ number of
  taxpayers).
- **Life expectancy**: ISTAT — Tavole di mortalità della popolazione residente, life expectancy
  at birth (both sexes), 2023. Pulled via the ISTAT SDMX REST API
  (`esploradati.istat.it/SDMXWS/rest`), dataflow `IT1,26_295,1.0`, `DATA_TYPE=LIFEXP`.
- **Fertility**: ISTAT — Indicatori di fecondità, total fertility rate (all citizenships), 2023.
  Same SDMX API, dataflow `IT1,25_326,1.0`, `DATA_TYPE=TOTFERR`.
- **Province boundaries**: OpenPolis/ISTAT-Limits GeoJSON, simplified and re-projected
  (equirectangular, cos-latitude corrected) into the SVG paths baked into `map_data.json`.
  Sud Sardegna's boundary is a manual union of the four historical provinces it replaced
  (Carbonia-Iglesias, Ogliastra, Olbia-Tempio, Medio Campidano) to match the current 107-
  province division used by both the income and ISTAT datasets.

If you need to re-fetch or extend a metric from ISTAT's SDMX API: territorial codes for
provinces don't follow one consistent pattern (most are 5-char NUTS3 codes like `ITC11`, but
newer provinces — Monza, Fermo, Barletta-Andria-Trani, Sud Sardegna — use non-standard `IT1xx`
codes, and a few names differ slightly from this repo's naming, e.g. ISTAT's "Bolzano / Bozen"
vs. this repo's "Bolzano/Bozen"). The API also rate-limits to ~5 requests/minute and rejects
very long `REF_AREA` OR-lists (chunk province codes into groups of ~12 joined by `+`).

## Regenerating `index.html` from the JSON files

There is no script in this repo that does this automatically — past sessions injected updated
`map_data.json` content into `index.html` via a one-off Python snippet that replaces the
`const MAP_DATA = …;` literal in place (matching from `"const MAP_DATA = "` to the following
`";\n\nconst RAMP"`). If you add a new metric or refresh a data year, update `map_data.json`
first, then re-run an equivalent replace rather than hand-editing the embedded JSON blob.
