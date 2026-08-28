# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single self-contained HTML page (`index.html`) showing an interactive choropleth map of
Italy's 107 provinces, with a popup-menu toggle between eleven metrics: average income, life
expectancy at birth, total fertility rate, mean annual temperature, annual precipitation,
population density, a live current-temperature reading fetched client-side from Open-Meteo, the
strongest party/list in each province at the 2022 general election, the unemployment rate, a
school-achievement level (INVALSI, region-level), and the share of foreign residents. A
static satellite basemap sits behind the choropleth at all times, showing through via
semi-transparent province fills. The page supports DE/IT/EN language switching and a manual
light/dark theme toggle (with a glow accent in dark mode). There is no build step, no
server-side code, and no package.json — the page is opened directly in a browser or served as a
static file. It is deployed via GitHub Pages at
`https://helmutqualtinger.github.io/Italia-Maps/`.

There is a second, analogous page, `index-ch.html`, showing the same seven *continuous* metrics
(income, life expectancy, fertility, temperature, precipitation, population density, live
temperature — no election or unemployment metric yet) for Switzerland's 26 cantons instead of
Italy's provinces. It's a separate self-contained file with its own embedded dataset
(`MAP_DATA_CH`) — see "Switzerland page" below for what differs from `index.html`. The two pages
don't share any runtime state (separate live-temperature cache key) but do share
`localStorage['lang']`/`localStorage['theme']` since they're served from the same origin.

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
  `populationDensity`, `currentTemperature`, `electionParty`, `unemploymentRate`, `schoolLevel`,
  `foreignResidents`) with each metric's label, formatter, and unit label. Adding a metric means
  adding an entry to `metrics` in *all three* language blocks, plus the matching field on every
  feature in `MAP_DATA`, plus a `<button data-metric="...">` in `#metric-menu`, plus an entry in
  each language's `sources` object (see below) and, if the side panel should show it, a
  `...RowLabel` string plus the matching `stat-row` line in `selectProvince()`. Adding a language
  means adding a new top-level key with every field the other two have.
- `currentLang` — persisted to `localStorage['lang']`, defaulting to the browser's language if
  it's one of `de`/`it`/`en`. `t()` returns the active language's `I18N` entry;
  `applyTexts()` pushes it into the DOM (labels, placeholders, the source list, `<title>`, `lang`
  attr).
- Data provenance is shown as a structured source list (`#source-list` inside `<footer>`), not a
  single prose paragraph: each language's `I18N` entry has a `sources` object keyed by metric
  (plus a `boundaries` entry for the province-boundary/Sud-Sardegna note), each value a
  `{ label, text }` pair. `applyTexts()` renders it as one `.source-item` per key, in object
  insertion order, via a CSS multi-column layout (`column-width` on `.source-list`) rather than a
  fixed grid, so it reflows to the available width. Adding a metric means adding a `sources`
  entry (in the same key, in all three languages) alongside its `metrics` entry, not appending to
  a paragraph.
- `RAMP` / `rampColor()` — a diverging red→neutral→blue color scale (bad→good) shared by all
  continuous metrics. `INVERT_METRICS` (`temperature`, `currentTemperature`,
  `unemploymentRate`) flips which end of the ramp a high value maps to, for metrics where
  "high = good" doesn't hold the way it does for income/life expectancy/fertility/precipitation/
  density; `colorFor()` and the legend gradient (`LEGEND_GRADIENT` / `LEGEND_GRADIENT_REV`) both
  consult it. The rank-view legend labels (`rankNumLabel`) are intentionally invert-independent —
  rank 1 and rank N always sit on the same left/right side of the bar regardless of
  `INVERT_METRICS`, only the *color* at each end flips.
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
- `electionParty` ("Stärkste Partei") is the one *categorical* metric — every other metric is
  continuous and colored via `rampColor()`/`RAMP`, but "which party won" is nominal data with no
  natural ordering, so it's handled through a separate, explicit branch rather than forced
  through the diverging-ramp machinery. `CATEGORICAL_METRICS` (currently just `electionParty`)
  flags it; `PARTY_COLORS` maps each short party name (`f.electionParty`, e.g. `"Fratelli
  d'Italia"`) to a real-world party color (sourced from Wikipedia's `Modulo:Partiti/Configurazione`
  color table) that `colorFor()` returns directly, bypassing `RAMP`/`INVERT_METRICS` entirely.
  `f.electionPartyShare` (the winning list's vote share, a plain number) is what `metricStats()`
  actually sorts/min/max/medians on for this metric — `_rank` and the rank list order therefore
  read as "most dominant win → closest race", not alphabetical — while `f.electionParty` itself
  (the party name string) is what's displayed via `fmt: v => v` (identity; party names aren't
  translated, they're proper nouns) and what the tooltip/side-panel/rank-list show as the
  "value". `paint()` hides `#view-group` (the Wert/Rang toggle) for categorical metrics, since
  toggling it has no visible effect — the map color never depends on `currentView` here — and
  swaps the gradient `.legend`/`#legend-bar` for `#legend-categories`, a dynamically built row of
  color-swatch-plus-count chips (one per party actually won, sorted by province count). The stat
  cards repurpose "highest/lowest/median value" as "highest/lowest/median *winning share*"
  (`stats.ranked[0]`/`stats.ranked[last]` give the corresponding party name) — a deliberate reuse
  of the existing min/max/median semantics rather than inventing new stat-card slots. If you add
  another categorical metric, follow this same pattern: a `*Share` numeric field to sort on, a
  `PARTY_COLORS`-style lookup, and register it in `CATEGORICAL_METRICS`.
- `schoolLevel` ("Schulniveau (INVALSI)") is the one metric that is **not actually province-level
  data** — it's a per-*region* INVALSI test score (mean WLE-200 score, Italian + Math, Grade 10,
  school year 2025/26) copied onto every province in that region (Bolzano and Trento get their
  own value each, since INVALSI reports them separately as autonomous provinces). This is a
  deliberate, user-confirmed tradeoff: genuine OECD PISA scores exist for Italy only at
  macro-area/region level (no province dataset), and INVALSI's own province-level open dataset
  (which existed once) is gone — its catalog link now 404s (verified directly against
  `serviziostatistico.invalsi.it`). Expect the map to render in visible region-sized color
  blocks for this metric — that is correct, not a bug. If INVALSI ever re-publishes real
  province-level scores, prefer switching to those over this regional-repeat approach.
- `foreignResidents` ("Ausländeranteil") is a genuine per-province metric: % of resident
  population holding foreign citizenship, computed as ISTAT foreign-resident count (1 January
  2025, dataflow `IT1,29_317_DF_DCIS_POPSTRCIT1_1`, `DATA_TYPE=FJAN`, `CITIZENSHIP=WORLD`) ÷
  ISTAT total resident population (same date, already in this repo as `population_by_province.json`
  from the density metric). Not in `INVERT_METRICS` — deliberately neutral, since unlike
  unemployment/temperature there's no "high = bad" framing that belongs on this metric.
- The map has a static satellite basemap: `#map-svg`'s first child is a single `<image
  href="italy-satellite.jpg">` sized to exactly fill the `0 0 700 900` viewBox, sitting behind
  every `path.province` element (paths are appended after it via `svg.appendChild`, so z-order is
  free). `path.province`'s `fill-opacity: 0.5` (in the base rule, not per-metric) is what lets it
  show through under every metric's coloring, all the time — this isn't a toggle. See
  `italy-satellite.jpg`'s entry below for how the image's geographic bounding box was derived to
  line up with this specific viewBox.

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
- `election_by_province.json` — `{acr: {party, share, votes, total}}`, the 2022 Camera dei
  Deputati proportional-list result per province (winning list's short party name, its vote
  share, its votes, and total list votes cast). Folded into `map_data.json`'s `electionParty`/
  `electionPartyShare` fields; the full per-list breakdown (not just the winner) isn't kept
  anywhere in this repo — regenerate from the source CSV described below if you need it.
- `unemployment_by_province.json` — `{acr: rate}`, ISTAT Labour Force Survey unemployment rate
  (ages 15–74, both sexes) per province, 2023, one decimal place. Folded into `map_data.json`'s
  `unemploymentRate` field.
- `school_level_by_province.json` — `{acr: score}`, INVALSI Grade 10 mean WLE-200 score
  (average of Italian and Math), school year 2025/26, **repeated across every province in the
  same region** since INVALSI only publishes this at region level (see the `schoolLevel` bullet
  above for why). Folded into `map_data.json`'s `schoolLevel` field.
- `foreign_residents_by_province.json` — `{acr: percentage}`, % of resident population with
  foreign citizenship per province, 1 January 2025, one decimal place. Folded into
  `map_data.json`'s `foreignResidents` field.
- `og-image-source.html` / `og-image.png` — the Open Graph / Twitter Card preview image (a
  1200×630 static HTML card with the same pre-colored mini map as the main page, screenshotted
  and cropped to size). Regenerate both if the color ramp or headline copy changes; there is no
  build script, just re-run the same Python color-computation + screenshot steps by hand.
- `italy-satellite.jpg` — the cloud-free satellite basemap drawn behind the choropleth (see
  `#map-svg`'s `<image>` element in `index.html`; `path.province` uses `fill-opacity: 0.5` so it
  shows through). Source: NASA GIBS WMS, `LAYERS=BlueMarble_NextGeneration`, `CRS=EPSG:4326`
  (plain lat/lon, no Mercator distortion to correct for), requested at
  `BBOX=35.405,6.446,47.190,18.787&WIDTH=1400&HEIGHT=1800`. That bbox isn't arbitrary — it's the
  inverse of this repo's own SVG projection: since `map_data.json`'s paths use an equirectangular
  (plate carrée) projection with a constant per-axis scale/offset, `x = a·lon + b` and
  `y = c·lat + e` hold exactly for every path vertex, so the affine `(a, b, c, e)` was recovered
  by least-squares-fitting each province's *path centroid* (polygon centroid computed from the
  `M`/`L`/`Z` path data — straight-line vertices, no curves) against that feature's `lat`/`lon`
  capital coordinate (dropping SU/ME/LI/SA/NA/RC/CH/TP from the fit — large or multi-part
  provinces where the capital sits far from the shape's true centroid, e.g. Sud Sardegna is a
  merger of four former provinces; R² without them is 0.997/0.998). Feeding the viewBox corners
  `(0,0)` and `(700,900)` through the *inverse* of that fit gives the lon/lat bbox above, so the
  image's four corners line up with the SVG viewBox's four corners essentially exactly — verified
  by rendering every province path on top of the fetched JPEG and confirming coastlines match
  (they do, to a few pixels, across the whole peninsula, Sicily, and Sardinia). If `map_data.json`
  is ever regenerated with a different projection/viewBox, this fit — and the image — needs
  redoing the same way, not reused as-is.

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
- **Strongest party**: Ministero dell'Interno (Eligendo), 25 September 2022 Camera dei Deputati
  election, proportional-list vote (`VOTI LISTE`). Source file is
  `Politiche2022_Scrutini_Camera_Italia.csv`, an official-results mirror published by
  [onData](https://github.com/ondata/elezioni-politiche-2022) (comune-level rows, UTF-8,
  `;`→`,` re-delimited, ISTAT comune code added) — not re-hosted in this repo, download fresh
  from that project if regenerating. Aggregated by summing `VOTI LISTE` per `PROVINCIA`/`LISTA`
  across all comuni in a province (each comune contributes at most one row per list, since a
  list backs only one candidate per `collegio uninominale`, so this sum never double-counts);
  the province's `electionParty` is the list with the most summed votes, `electionPartyShare`
  its percentage of that province's total list votes. Province names in the CSV were matched to
  this repo's sigle by normalizing case/accents/punctuation — all 106 matched automatically
  (`REGGIO NELL' EMILIA`→RE, `FORLI'-CESENA`→FC, `L'AQUILA`→AQ, etc.). Full official party names
  were shortened for display (e.g. `FRATELLI D'ITALIA CON GIORGIA MELONI`→"Fratelli d'Italia",
  `PARTITO DEMOCRATICO - ITALIA DEMOCRATICA E PROGRESSISTA`→"Partito Democratico"). **Valle
  d'Aosta (AO) is not in the onData/Eligendo list-vote file at all** — that region elects its
  one Camera seat through a single winner-take-all constituency with no proportional/list
  component, so there's no "list vote" to aggregate. Its entry was filled in by hand from
  Wikipedia's `Circoscrizione Valle d'Aosta (Camera dei deputati)` article (sourced from
  `elezionistorico.interno.gov.it`): winner Franco Manes, list "Vallée d'Aoste – Autonomie
  Progrès Fédéralisme", 20,763 of 53,746 votes cast. Party colors (`PARTY_COLORS` in
  `index.html`) are taken from Wikipedia's `Modulo:Partiti/Configurazione` color table, not
  invented — check that table before adding a party that isn't already in `PARTY_COLORS`.
- **Unemployment rate**: ISTAT — Rilevazione sulle forze di lavoro (Labour Force Survey),
  unemployment rate, ages 15–74, both sexes, 2023. Pulled via the SDMX REST API, dataflow
  `IT1,151_914,1.0` (`DATA_TYPE=UNEM_R`, `SEX=9`, `AGE=Y15-74`, `EDU_LEV_HIGHEST=99`,
  `CITIZENSHIP=TOTAL`, `DURATION_UNEMPLOYMENT=TOTAL`), `REF_AREA` using the `CL_ITTER107`
  codelist matched to this repo's sigle by province name (same normalize-and-match approach as
  the election data; all 105 non-Alto-Adige provinces matched automatically). **Bolzano and
  Trento are the exception**: the survey doesn't publish separate NUTS3 estimates for them
  (`ITD10`/`ITD20` return no data) — it reports at the autonomous-province level instead
  (`ITD1`/`ITD2`, the same codes used for Alto Adige/Südtirol and Trentino as NUTS2-equivalent
  regions), so that's what `unemploymentRate` uses for those two. Inverted on the map
  (`INVERT_METRICS`) since high unemployment is bad, unlike income/life expectancy/fertility.
- **School level (INVALSI)**: INVALSI (Istituto nazionale per la valutazione del sistema
  educativo di istruzione e di formazione) — national standardized-test census, Grade 10 (2nd
  year of upper secondary school), school year 2025/26, mean WLE-200 score averaged across
  Italian and Mathematics. Downloaded from INVALSI's own statistical-service catalog
  (`serviziostatistico.invalsi.it`, "dati sottostanti le dashboard di Tableau del Rapporto
  2025/2026") as a CSV keyed by `Ripartizione_geografica` (region name), `GRADO`, and `MATERIA`.
  **This is region-level, not province-level** — a genuine, currently-downloadable
  province-level INVALSI dataset does not exist (a `dati-provinciali-di-popolazione` dataset
  referenced in older INVALSI/press coverage now 404s on INVALSI's own site, confirmed directly).
  Real OECD PISA scores have the same limitation in Italy — published only at macro-area/region
  level — so this INVALSI series is the closest genuine substitute at the finest granularity
  actually available; the user explicitly chose "real INVALSI score, repeated per province
  within its region" over an artificial province-level estimate. Every province in a region gets
  that region's score, except Bolzano and Trento, which INVALSI reports separately (`Prov. aut.
  Bolzano (l. it.)` / `Prov. aut. Trento`) and which map onto the BZ/TN provinces individually
  rather than a shared Trentino-Alto Adige value. Not inverted (`INVERT_METRICS`) — higher score
  reads as "better", same convention as income/life expectancy.
- **Foreign residents**: ISTAT — foreign citizens resident on 1 January 2025, per province,
  divided by total resident population on the same date (`population_by_province.json`, already
  in this repo from the density metric). Pulled via the SDMX REST API, dataflow
  `IT1,29_317_DF_DCIS_POPSTRCIT1_1` (DSD `DCIS_POPSTRCIT1`, `DATA_TYPE=FJAN`, `SEX=9`,
  `CITIZENSHIP=WORLD` for "all countries combined"); note this is a *different* dataflow from
  `IT1,29_7,1.0` ("Resident foreigners on 1st January" by name) — that one's declared name is
  misleading, its actual content is general population by sex/age, not a foreigners breakdown,
  and querying it for `DATA_TYPE=FJAN`/`PERCFORPOP` reliably returns `NoRecordsFound` (confirmed
  directly; don't waste time re-trying it). `REF_AREA` via `CL_ITTER107`, same normalize-and-match
  approach as the election/unemployment data, with `ITD10`→BZ and `ITC20`→AO handled as the usual
  manual exceptions. All 107 provinces matched with a single wildcard `REF_AREA` query (no
  chunking needed — this dataflow responds quickly). Not inverted (`INVERT_METRICS`) —
  deliberately neutral, since immigration share isn't framed as "good" or "bad" the way
  unemployment or life expectancy are.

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

## Switzerland page (`index-ch.html`)

A second, independent page with the identical feature set as `index.html` — same seven metrics
(income, life expectancy, fertility, temperature, precipitation, population density, live
current temperature), same DE/IT/EN language toggle, same light/dark theme with glow accent,
same popup metric menu and value/rank toggle, same diverging color ramp — but at the level of
Switzerland's 26 cantons instead of Italy's 107 provinces. It was generated by mirroring
`index.html`'s structure line-for-line rather than by sharing code, so the two pages can and do
drift independently; if you change shared-feeling logic (e.g. `rampColor()`, the glow/theme CSS,
the metric-menu open/close behavior) in one file, check whether the same fix applies to the
other.

What's different from `index.html`, mechanically:

- The embedded dataset is `MAP_DATA_CH` (not `MAP_DATA`) — a deliberate rename so the two
  inline-JSON blobs can never be confused when grepping or regenerating one from its source
  JSON. Regenerate it the same way as `index.html`/`MAP_DATA` (see above), just matching
  `"const MAP_DATA_CH = "` … `";\nconst RAMP"` instead (no blank line before `const RAMP` in
  this file — cosmetic, doesn't matter).
- CSS class and JS identifiers use `canton` where `index.html` uses `province`
  (`path.canton` instead of `path.province`, `selectCanton()` instead of `selectProvince()`),
  so the two files read correctly on their own terms even though the surrounding logic
  (`paths[f.acr]`, `allFeatures`, `metricStats()`, etc.) keeps the same names as `index.html`.
- The live-temperature cache key is `localStorage['svizzeraMaps.liveTemp.v1']`, distinct from
  `index.html`'s `italiaMaps.liveTemp.v1`. This is required, not cosmetic: several canton
  abbreviations collide with Italian province sigle that mean something completely different
  (`AG`, `AR`, `BS`, `FR`, `GE`, `GR`, `LU` all exist on both maps), so sharing one cache key
  would silently apply, say, Ticino's live temperature to Italy's Agrigento.
- Number formatting uses the `-CH` locale variants (`de-CH`/`it-CH`/`en-CH`) instead of
  `-DE`/`-IT`/`-US`, so large numbers render with Switzerland's apostrophe thousands separator
  (e.g. `CHF 110'007`) rather than a period or comma. Income is prefixed `CHF ` instead of `€`.
- The canton `region` field holds the BFS "Grossregion" (Zürich, Espace Mittelland,
  Nordwestschweiz, Zentralschweiz, Ostschweiz, Genferseeregion, Ticino) — the official
  NUTS-2-equivalent grouping of cantons, analogous to how `index.html`'s `region` field holds
  each province's Italian region.
- The map viewBox is `0 0 760 492` (Switzerland's much more landscape-oriented bounding box)
  versus Italy's `0 0 700 900`.

### Data files (source data, not read by `index-ch.html` at runtime)

Same pattern as the Italy data files — human-readable provenance, not fetched by the page:

- `map_data_ch.json` — the full dataset embedded in `index-ch.html` (canton SVG paths + all
  static metrics + `lat`/`lon` per canton). `currentTemperature` is not in here — it's fetched
  live at runtime, same mechanism as `index.html`.
- `income_by_canton.json`, `life_expectancy_by_canton.json`, `fertility_by_canton.json`,
  `temperature_by_canton.json`, `precipitation_by_canton.json`, `density_by_canton.json`,
  `population_by_canton.json` — one metric each, keyed by canton abbreviation (e.g. `"ZH"`,
  `"TI"`), as pulled from source.
- `capital_coords_by_canton.json` — `{acr: {lat, lon}}` for each canton capital, geocoded via
  Open-Meteo's geocoding API (`geocoding-api.open-meteo.com/v1/search`) and disambiguated by
  matching the returned `admin1` region against the canton. Folded into `map_data_ch.json`'s
  `lat`/`lon` fields and queried by the live-temperature fetch — re-geocode from here if you
  need to regenerate `map_data_ch.json`. Note Sion's geocoding result only appears without a
  `language` query parameter (the German-language search returns no Swiss result for it).

### Data provenance

- **Income**: Eidgenössische Steuerverwaltung (ESTV) — direct federal tax statistics for
  natural persons, tax period 2019 ("Kennzahlen"/Tabelle 1a per canton,
  `estv.admin.ch/estv/de/home/die-estv/steuerstatistiken-estv/allgemeine-steuerstatistiken/direkte-bundessteuer/dbst-np-kanton-ab-1983.html`).
  Computed the same way as Italy's income metric: total taxable income (`Steuerbares Einkommen`,
  summed across both the "mit Belastung" and "ohne Belastung durch die direkte Bundessteuer"
  taxpayer groups) ÷ total number of taxpayers in that same combined group. 2019 is the most
  recent tax period for which ESTV publishes this per-canton "Tabelle 1a" breakdown in this
  series; later years (2020–2022) are on the same ESTV page but under differently-named table
  variants that don't expose the same clean totals-with-and-without-liability split, so 2019 was
  used for consistency across all 26 cantons rather than mixing vintages.
- **Life expectancy**: Bundesamt für Statistik (BFS), life expectancy at birth, average of both
  sexes, period 2022/23 (`de.wikipedia.org/wiki/Liste_der_Schweizer_Kantone_nach_Lebenserwartung`,
  itself sourced from BFS).
- **Fertility**: BFS — "Zusammengefasste Geburtenziffer nach Kanton, 1981–2024" (asset
  `dam-api.bfs.admin.ch/hub/api/dam/assets/36142182/master`, sources BEVNAT/ESPOP/STATPOP). Uses
  the 2024 value (the most recent year with data for all 26 cantons); 2023 values are the
  natural fallback if this table is ever re-pulled and 2024 is missing for some cantons.
- **Temperature & precipitation**: MeteoSchweiz — Klimanormwerte (climate normals) 1991–2020,
  annual mean temperature and annual precipitation sum
  (`data.geo.admin.ch/ch.meteoschweiz.klima/normwerte/normwerte.zip`, files `tre200m0` and
  `rre150m0`). Unlike Italy's ISTAT temperature table, MeteoSwiss's normal-values network doesn't
  have a station in every canton capital, so a nearest-available substitute station was used
  where needed — clearly worth checking before reusing this data:
  - Direct capital station (temperature *and* precipitation): ZH (Zürich/Fluntern), BE
    (Bern/Zollikofen), LU, UR (Altdorf), GL, FR (Fribourg/Grangeneuve), BS/BL (both use
    Basel/Binningen — Liestal itself has no station), SH, SG, GR (Chur), AG (Buchs/Aarau — the
    station is literally named for Aarau), VS (Sion), NE (Neuchâtel), GE (Genève/Cointrin), JU
    (Delémont).
  - Direct capital station for precipitation only (temperature uses a substitute, since
    MeteoSwiss's precipitation-only rain-gauge network is denser than its full climate
    stations): SZ (temp via Einsiedeln, same canton, higher elevation), OW/NW (temp via Luzern,
    nearest lowland station), AR (temp via St. Gallen), AI (temp via St. Gallen), TG (temp via
    Aadorf/Tänikon), TI (temp via Magadino/Cadenazzo, ~5 km from Bellinzona), VD (temp via Pully,
    ~3 km from Lausanne).
  - Substitute station for both metrics: ZG (Wädenswil — Zugerberg exists but is a mountain
    station, not representative of Zug town), SO (Wynau).
  All of these substitutions are same-region, elevation-matched nearest neighbors, not
  arbitrary — see the reasoning inline above before swapping any of them for a different
  station.
- **Population density**: computed — BFS permanent resident population (30 September 2025) ÷
  official canton land area, both via the German Wikipedia summary table
  `de.wikipedia.org/wiki/Kantone_der_Schweiz` (itself BFS-sourced: ESPOP quarterly population
  estimate and BFS/swisstopo land area figures). Like Italy's density metric, this is heavily
  right-skewed (Basel-Stadt ≈5,450/km² vs. Graubünden ≈29/km²) — the "Rank" view reads much
  better than "Value" for this metric.
- **Current temperature**: Open-Meteo (`api.open-meteo.com/v1/forecast`, `current=temperature_2m`),
  fetched live in the visitor's browser exactly like `index.html`'s mechanism — see
  `loadLiveTemperatures()`. Coordinates are the canton-capital points from
  `capital_coords_by_canton.json`.
- **Canton boundaries**: generalized boundaries from swisstopo VECTOR200-derived data, pulled as
  TopoJSON from the `mikpan/ch-maps` GitHub repository (`topo/ch-cantons.json`), converted to
  GeoJSON and simplified (mapshaper, ~25% point retention — chosen to land at a similar
  points-per-feature density as `map_data.json`'s province paths) before re-projecting
  (equirectangular, cos-latitude corrected, same method as Italy) into the SVG paths baked into
  `map_data_ch.json`. The source file has no per-canton names/codes, only a numeric `id` (1–26)
  — these are the standard BFS canton numbers (1=Zürich … 26=Jura); verified by checking each
  polygon's bounding box contains that canton's known capital coordinates before trusting the
  mapping.
