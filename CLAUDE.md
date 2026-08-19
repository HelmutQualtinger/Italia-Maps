# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single self-contained HTML page (`index.html`) showing an interactive choropleth map of
Italy's 107 provinces, with a popup-menu toggle between seven metrics: average income, life
expectancy at birth, total fertility rate, mean annual temperature, annual precipitation,
population density, and a live current-temperature reading fetched client-side from Open-Meteo.
The page supports DE/IT/EN language switching and a manual light/dark theme toggle (with a glow
accent in dark mode). There is no build step, no server-side code, and no package.json — the
page is opened directly in a browser or served as a static file. It is deployed via GitHub
Pages at `https://helmutqualtinger.github.io/Italia-Maps/`.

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

- `I18N` — one object per language (`de`/`it`/`en`) holding every UI string plus a nested
  `metrics` map (`income`, `lifeExpectancy`, `fertility`, `temperature`, `precipitation`,
  `populationDensity`) with each metric's label, formatter, and unit label. Adding a metric
  means adding an entry to `metrics` in *all three* language blocks, plus the matching field
  on every feature in `MAP_DATA`, plus a `<button data-metric="...">` in `#metric-menu`. Adding
  a language means adding a new top-level key with every field the other two have.
- `currentLang` — persisted to `localStorage['lang']`, defaulting to the browser's language if
  it's one of `de`/`it`/`en`. `t()` returns the active language's `I18N` entry;
  `applyTexts()` pushes it into the DOM (labels, placeholders, footer, `<title>`, `lang` attr).
- `RAMP` / `rampColor()` — a diverging red→neutral→blue color scale (bad→good) shared by all
  metrics. `INVERT_METRICS` (currently just `temperature`) flips which end of the ramp a high
  value maps to, since "high = good" doesn't hold for temperature the way it does for the
  other three; `colorFor()` and the legend gradient (`LEGEND_GRADIENT` /
  `LEGEND_GRADIENT_REV`) both consult it. The rank-view legend labels (`rankNumLabel`) are
  intentionally invert-independent — rank 1 and rank N always sit on the same left/right side
  of the bar regardless of `INVERT_METRICS`, only the *color* at each end flips.
- `paint()` — recomputes stats for the active metric and repaints province fills, legend,
  stat cards, and the rank list. Called on every metric/view/language toggle.
- `currentView` (`'value'` vs `'rank'`) — switches coloring between raw value and percentile
  rank, independent of which metric is selected.
- Metric selection is a popup menu (`#metric-dropdown` / `#metric-trigger` / `#metric-menu`),
  not a segmented button row — opens on trigger click, closes on outside click, Escape, or
  item selection. The Wert/Rang (value/rank) toggle is still a two-button segmented control.
- Theme: `theme` persisted to `localStorage['theme']`, defaulting to
  `prefers-color-scheme`. Applied via `data-theme="light"|"dark"` on `<html>`; the dark-mode
  CSS custom properties `--glow`/`--glow-strong` drive the glow accents (transparent in light
  mode, so the same `box-shadow`/`filter` rules are safe in both themes). Do **not** add a CSS
  `transition` on `box-shadow` for glow-bearing elements — Chromium fails to animate a
  box-shadow whose value is entirely `var()`-driven and gets stuck at the pre-toggle value
  (confirmed via `getComputedStyle`); the glow is applied instantly instead.
- `currentTemperature` ("Temperatur jetzt") is the one metric fetched live, client-side, from
  Open-Meteo's forecast API — everything else is baked into `MAP_DATA` at data-prep time. Each
  feature carries `lat`/`lon` (the province capital's geocoded coordinates); `loadLiveTemperatures()`
  batches all 107 into a *single* Open-Meteo request (`?latitude=lat1,lat2,…&longitude=lon1,lon2,…`
  — Open-Meteo returns one array entry per coordinate pair, in request order) rather than 107
  separate calls, both for speed and so the free API doesn't rate-limit/block the page. The
  result is cached in `localStorage['italiaMaps.liveTemp.v1']` as `{ts, data}` for
  `LIVE_TEMP_TTL_MS` (1 hour); a fresh fetch only happens once that expires. On fetch failure it
  falls back to a stale cache if one exists, otherwise leaves whatever value is already in
  memory alone — never crashes or blanks the map. Every feature's `currentTemperature` is
  seeded to its static `temperature` (the historical average) at page load specifically so nothing
  in `paint()`/`metricStats()`/`colorFor()` ever has to null-check it; the live fetch just
  overwrites that placeholder once it lands, then calls `paint()` again if that metric is
  active. `updateLiveStatus()` (called from `paint()`) shows a loading-vs-updated-at-HH:MM
  string next to the toolbar (`#live-status`) whenever this metric is selected. If you add
  another live-fetched metric, follow the same seed-with-a-static-fallback pattern rather than
  threading null checks through the shared rendering code — that's what makes one async metric
  coexist with six synchronous ones without special-casing everywhere.

### Data files (source data, not read by `index.html` at runtime)

`index.html` is fully self-contained — the JSON files below are kept as human-readable source
data and provenance, but the page does not fetch them:

- `map_data.json` — the full dataset embedded in `index.html` (province SVG paths + all
  static metrics + `lat`/`lon` per province). This is what actually gets inlined into the page;
  `currentTemperature` is not in here — it's fetched live at runtime (see above).
- `income_by_province.json`, `life_expectancy_by_province.json`, `fertility_by_province.json`,
  `temperature_by_province.json`, `precipitation_by_province.json`,
  `density_by_province.json`, `population_by_province.json` — one metric each (population is
  the raw input `density` was computed from, not a metric on the map itself), keyed by
  province sigla (e.g. `"MI"`, `"TO"`), as pulled from source.
- `capital_coords_by_province.json` — `{acr: {lat, lon}}` for each province capital, geocoded
  via Open-Meteo's geocoding API (`geocoding-api.open-meteo.com/v1/search`) and disambiguated
  by matching the returned `admin1` region against the province's known region. This is what
  gets folded into `map_data.json`'s `lat`/`lon` fields and is what the live-temperature fetch
  queries against — re-geocode from here (not from scratch) if you need to regenerate
  `map_data.json`.
- `og-image-source.html` / `og-image.png` — the Open Graph / Twitter Card preview image (a
  1200×630 static HTML card with the same pre-colored mini map as the main page, screenshotted
  and cropped to size). Regenerate both if the color ramp or headline copy changes; there is no
  build script, just re-run the same Python color-computation + screenshot steps by hand.

### Data provenance

- **Income**: MEF (Ministero dell'Economia e delle Finanze) — "Redditi e principali variabili
  IRPEF su base comunale", tax year 2022, aggregated per province (total income ÷ number of
  taxpayers).
- **Life expectancy**: ISTAT — Tavole di mortalità della popolazione residente, life expectancy
  at birth (both sexes), 2023. Pulled via the ISTAT SDMX REST API
  (`esploradati.istat.it/SDMXWS/rest`), dataflow `IT1,26_295,1.0`, `DATA_TYPE=LIFEXP`.
- **Fertility**: ISTAT — Indicatori di fecondità, total fertility rate (all citizenships), 2023.
  Same SDMX API, dataflow `IT1,25_326,1.0`, `DATA_TYPE=TOTFERR`.
- **Temperature**: ISTAT — "Dati meteoclimatici ed idrologici", mean annual temperature of the
  province capital municipality (Tavola 1 of the yearly XLSX release under
  istat.it/tavole-di-dati, not the SDMX API — this table isn't in SDMX). 2023 where available;
  a handful of cities (Parma, Modena, Ravenna, Rimini, Macerata, Oristano) fall back to their
  latest non-missing year (2021 or 2022). Nuoro has no ISTAT station record at all — its value
  is a rough estimate from independent climate-data sites, not an official figure. Barletta-
  Andria-Trani's three co-capitals are averaged into one value.
- **Precipitation**: ISTAT — same "Dati meteoclimatici ed idrologici" XLSX as temperature
  (Tavola 2), total annual precipitation (mm) of the province capital municipality, 2023 where
  available (Parma, Modena, Ferrara, Ravenna, Frosinone, Oristano fall back to 2021/2022).
  Unlike temperature, every capital has a value here — no Nuoro-style gap. Not inverted: heavy
  rain reads blue, drought reads red, matching how rainfall maps are conventionally drawn.
- **Population density**: computed, not fetched pre-computed — resident population (ISTAT
  SDMX, dataflow `IT1,22_389,1.0`, `DATA_TYPE=JAN`, `SEX=9`, `AGE=TOTAL`,
  `MARITAL_STATUS=99`, 1 January 2025) divided by land area (ISTAT SDMX, dataflow
  `IT1,729_1050,1.0`, `DATA_TYPE=TOTAREA2`, km², 2023). Both source series sum exactly to
  Italy's published totals (58,943,464 residents; 302,109.57 km²), which is how they were
  validated. Population density is heavily right-skewed (Napoli ≈2,511/km² vs. a ≈173/km²
  median) — the linear "Value" color scale is dominated by that handful of dense provinces;
  the "Rank" view reads much better for this metric.
- **Current temperature**: Open-Meteo (`api.open-meteo.com/v1/forecast`, `current=temperature_2m`),
  fetched live in the visitor's browser, not baked into `map_data.json` — see the
  `loadLiveTemperatures()` note above for the batching/caching mechanics. Coordinates are the
  same province-capital points as the historical temperature/precipitation metrics, geocoded
  separately (see `capital_coords_by_province.json` above) since Open-Meteo needs lat/lon, not
  city names.
- **Province boundaries**: OpenPolis/ISTAT-Limits GeoJSON, simplified and re-projected
  (equirectangular, cos-latitude corrected) into the SVG paths baked into `map_data.json`.
  Sud Sardegna's boundary is a manual union of the four historical provinces it replaced
  (Carbonia-Iglesias, Ogliastra, Olbia-Tempio, Medio Campidano) to match the current 107-
  province division used by both the income and ISTAT datasets.

If you need to re-fetch or extend a metric from ISTAT's SDMX API: territorial codes for
provinces don't follow one consistent pattern (most are 5-char NUTS3 codes like `ITC11`, but
newer provinces — Monza, Fermo, Barletta-Andria-Trani, Sud Sardegna — use non-standard `IT1xx`
codes, and a few names differ slightly from this repo's naming, e.g. ISTAT's "Bolzano / Bozen"
vs. this repo's "Bolzano/Bozen", or "Reggio di Calabria" vs. "Reggio Calabria"). The API also
rate-limits to ~5 requests/minute and rejects very long `REF_AREA` OR-lists (chunk province
codes into groups of ~12 joined by `+`). Not every ISTAT dataset is on the SDMX API — the
temperature table above is a plain XLSX download instead; check istat.it's own "Tavole di dati"
pages before assuming SDMX has what you need.

## Regenerating `index.html` from the JSON files

There is no script in this repo that does this automatically — past sessions injected updated
`map_data.json` content into `index.html` via a one-off Python snippet that replaces the
`const MAP_DATA = …;` literal in place (matching from `"const MAP_DATA = "` to the following
`";\n\nconst RAMP"`). If you add a new metric or refresh a data year, update `map_data.json`
first, then re-run an equivalent replace rather than hand-editing the embedded JSON blob.
