# Data Pipeline and Deployment

The data refresh, the site build, and the deploy are one chain: the pipeline commits new data to `main`, and a successful refresh triggers the Pages build. No server runs anywhere — the published site is static files, and the daily commit is the deploy.

## The daily reservoir refresh

`refresh_reservoirs.py` rebuilds `reservoirs.json` every morning from observations dating to 2015:

- Fetches current storage from nine providers: the Bureau of Reclamation (RISE), the Natural Resources Conservation Service (AWDB), the U.S. Geological Survey (its modern OGC daily collection, with a pipeline-only key; ADR-098), the California Data Exchange Center (CDEC), the Colorado Division of Water Resources (CDSS telemetry — about 400,000 rows a morning against the service's own published 600,000-row daily quota), Salt River Project, the Montana Department of Natural Resources and Conservation, the U.S. Army Corps of Engineers (the CWMS Data API, Columbia Basin office only; ADR-102) and the Central Arizona Project (Lake Pleasant, one current record a day; ADR-104). `pipeline/providers.py` holds one adapter per provider and nothing else knows which service a reservoir came from.
- Every reservoir is keyed by its provider's station identifier (ADR-066), carries reviewed capacity evidence, and is admitted only through position-first dam matching plus four disagreement screens; candidates held back are named with their findings in the committed `admitted_*.json` files. The Geological Survey provider publishes no full level of its own, so the dam inventory decides every one of its denominators. Its adapter first read the keyless legacy service by decision ([ADR-080](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-080-build-the-usgs-provider-against-the-keyless-legacy-service-now.md)); [ADR-098](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-098-use-a-pipeline-only-key-for-the-usgs-ogc-service.md) moved it to the modern service with a key the pipeline holds and the browser never sees. A reservoir with no dam inventory record can be admitted on reviewed water reports (ADR-110), and the operator's current limit counts as full (ADR-111).
- **Refuses to repair a bad reading.** A reading a person has reviewed as false is excluded and the issue stays open with the provider; the value is never corrected (ADR-116).
- Computes percent full, weekly normals against both comparison periods, history rank, 7/30/365-day changes, and 12-month histories per reservoir, plus capacity-weighted drainage-area rollups (`huc.py`).
- Reads `normals.json` for the standard 1991–2020 normals and attaches them beside the ones it works out live. That file is built separately by `tools/build_normal_baselines.py` and committed, not fetched each morning. The comparison period is fixed, but a provider correction or reviewed exclusion can change the inputs: rebuild the affected reservoirs' references, then refresh their published records. A missing `normals.json` costs the standard period and nothing else — the publish still runs and every reservoir reports it as unavailable.
- **Keeps the last good record** when an individual source cannot be reached, marking it late data (daily sources are late after two days, month-end sources after 45).
- **Refuses to publish a broadly failed run** — a bad morning cannot wipe the file.
- Maintains the late-data tracking issue on GitHub.

`python refresh_reservoirs.py --dry-run` validates without writing.

The source audit also reports record highs above a reviewed full level or lows far below neighbouring readings (ADR-150). These are referrals for a person to check, not automatic exclusions. The refresh log is the complete referral list; GitHub's warning annotations may show less. Exact-value exclusions preserve source evidence and tracking issues, and a corrected provider value can return without removing the exclusion (ADR-116).

## The upstream index

`tools/build_upstream_index.py` traces every published reservoir once against the U.S. Geological Survey's Network-Linked Data Index over NHDPlus — position, COMID, contributing basin, then point-in-polygon against this project's own rosters — and commits `upstream_index.json` with the COMID as evidence (ADR-077). It is derived on demand rather than daily: it is rebuilt after an admission or a change to the snow network, because nothing else moves it. The tool screens rather than empties: `no_flowline`, `no_basin` and service errors carry their reasons, basins past 300,000 square miles are flagged for review, and a quota refusal aborts with nothing written. A failed browser fetch costs the details panel one row, not the page.

## The snow refresh

`refresh_snowpack.py` runs independently, so a snow-provider failure never blocks reservoir updates. It covers about 640 verified monitoring sites — each confirmed against full-resolution federal watershed geometry, with the official 1991–2020 comparison period. Up to 2% of stations may fail to answer before the day is refused: these are solar-powered radios in the mountains in winter, and "every one answered" is not a condition that holds daily at any scale — the absent stations are named in the log and counted in the payload as a separate fact from stations that answered with an old reading. Past 2%, something is wrong with the service rather than with a few stations, and the last complete file stays. Seasonal drainage-area values average station percentages and record how many sites reported. When a new water year starts, the run first copies the finished season, byte for byte, to a write-once archive under `data/snow/` (ADR-121).

## Precipitation, soil moisture, lakes and rivers

Four smaller refreshes run after the snow step, each independent of the others and each keeping its last complete file on failure:

- `refresh_station_readings.py` writes `precipitation.json` for the snow stations against a fixed history (ADR-125, ADR-129).
- `refresh_soil_moisture.py` writes `soil_moisture.json`, the seven-day change at the same stations (ADR-142).
- `refresh_lakes.py` writes `lakes.json` for natural terminal lakes, which have a level and a volume but no full level (ADR-112, ADR-118).
- `refresh_rivers.py` writes `rivers.json`, daily mean flow at reviewed gauges with no rank and no total (ADR-136). Natural gauges carry the survey's day-of-year percentiles, committed in `river_normals.json` (ADR-144).

`scripts/refresh-daily.sh` runs the whole sequence and commits the files that `data/generated-files.json` marks as staged by the refresh.

## The drought download

A checked downloader retrieves the U.S. Drought Monitor's weekly national D0–D4 polygons, verifies every feature describes the same week, and keeps the last good file when the service is unavailable. An analysis tool then computes the percent of each drainage area's land in each drought class and publishes the shares beside the polygons — at four area sizes now, regions through subbasins. The weekly run measures from the monitor's full-resolution archive and keeps ten years of weeks, which the drought page draws on demand (ADR-122, ADR-123). The three coarser levels each carry their own coverage file and archive, so a reader-chosen level never loses the week-over-week comparison (ADR-074); the subbasins are published for drought alone, because the coverage method answers at that size and storage and snow do not (ADR-088); tests hold the computation to shapes with known answers and to its own arithmetic, and the drought page refuses to draw polygons over figures from a different week.

## Reference data

Capacities (National Inventory of Dams, position-confirmed per dam) and the drainage-area roster ship as one versioned reference export. It changes when reviewed source data changes, not on the daily schedule. The Utah state boundary left it with the state mask (ADR-067): `utah-boundary.geojson` is still committed and still reviewed, because the assignment history depends on it, and nothing publishes or draws it. The export carries each area's code, name, and states — not the polygons, which stay committed in the repository as the assignment source while the maps draw outlines from the hosted Watershed Boundary Dataset.

Watershed scopes are a registry (`watershed_scopes.py`): each scope carries the hydrologic level it is expressed at (the level picks the service layer and the attribute the code arrives in), a plausibility band its unit count must land in, and a published flag. `published=False` means the geography exists to be fetched, measured, and reviewed and nothing draws it yet. The published set is regions, subregions and basins across the west (ADR-063), and the 571 subbasins joined it for the drought page alone (ADR-088). Keeping that level separate from the drawn set is what lets `reference.json` publish the roster once while each surface offers only the levels it has figures behind. Dam matching for candidate reservoirs confirms by position first and name second, screening out structures that could not hold the observed water.

## The workflows

| Workflow | Trigger | What it does |
|---|---|---|
| [Refresh](https://github.com/buschbrian/western-water-dashboard/blob/main/.github/workflows/refresh-data.yml) | Schedule (daily) | Runs the pipeline, applies the failure rules above, commits changed data to `main`. |
| [Deploy Pages](https://github.com/buschbrian/western-water-dashboard/blob/main/.github/workflows/deploy-pages.yml) | Push to `main`, successful refresh | Builds `dist/`, copies data payloads and redirects into the artifact, checks every public URL exists, and **fails if a data payload leaked into a JavaScript bundle**. |
| [CI](https://github.com/buschbrian/western-water-dashboard/blob/main/.github/workflows/ci.yml) | Push, pull request | TypeScript checks, Vitest, pytest, the SDK bundle budget, and Playwright smoke tests. Browser assertions read the expected reservoir count from the current payload, never from a hard-coded number. |
| [Hooks](https://github.com/buschbrian/western-water-dashboard/blob/main/.github/workflows/hooks.yml) | Push, pull request | The same pre-commit hooks a contributor runs locally, plus a separate secret scan. |
| Build capacity table, Build normal baselines, Probe RISE catalog | Manual only | Re-derive `capacities.json`, build missing 1991–2020 `normals.json` records where the Geological Survey key lives, and print what the Reclamation catalog publishes. None runs on a schedule. |

## Why the tests avoid today's numbers

The build runs the unit tests, and the refresh chain runs the build. A test asserting a literal percentage would turn the build red on a morning when no code changed — and a red build freezes the published numbers. So unit tests compare the typed code against the frozen oracle (`shared/reservoir-viz.js`) in a `node:vm` sandbox, pipeline tests use fixtures with known answers, and the smoke test derives its expectations from the payload it is testing against.
