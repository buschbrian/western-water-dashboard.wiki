# Data and Public API

The dashboard publishes the same checked JSON files it reads. The stable API paths are copies made during the site build — not separate datasets — so anything the site can show, you can fetch. The [data page](https://buschbrian.github.io/western-water-dashboard/data.html) documents every field; this page is the orientation.

## Published files

| File | Contents | Refresh |
|---|---|---|
| [`/api/reservoirs.json`](https://buschbrian.github.io/western-water-dashboard/api/reservoirs.json) | Current storage, changes, both comparison periods, 12-month histories, provider details, withdrawal notices, drainage-area and county assignments, coverage by state. | Every morning. |
| [`/api/snowpack.json`](https://buschbrian.github.io/western-water-dashboard/api/snowpack.json) | Daily site readings and drainage-area summaries for the water year, against the 1991–2020 climate period. | Every morning, independently of reservoirs. |
| [`/data/drought/usdm-huc6.json`](https://buschbrian.github.io/western-water-dashboard/data/drought/usdm-huc6.json) | Share of each basin's land in each U.S. Drought Monitor class, plain and cumulative — the default level. The same week is published at HUC-2 (`usdm-huc2.json`), HUC-4 (`usdm-huc4.json`) and HUC-8 (`usdm-huc8.json`, drought only, ADR-088). The three coarser levels each carry their own previous week for comparison. | Weekly. |
| [`/data/drought/usdm-current.geojson`](https://buschbrian.github.io/western-water-dashboard/data/drought/usdm-current.geojson) | The monitor's current national D0–D4 polygons, verified to describe one week. | Weekly. |
| [`/api/reference.json`](https://buschbrian.github.io/western-water-dashboard/api/reference.json) | Reviewed full levels with their dam-point evidence, the drainage-area roster at every offered level (code, name, states, opening box), and the capacity catalogue's provenance. No geometry: the maps draw outlines from the hosted Watershed Boundary Dataset, quantized to the view. | When reviewed source data changes. |
| [`/api/rivers.json`](https://buschbrian.github.io/western-water-dashboard/api/rivers.json) | Daily mean flow for 30 days at each reviewed river gauge, with its review tier and, for natural gauges, the survey's day-of-year percentiles (ADR-136, ADR-144). No rank and no total. Late and withdrawn gauges are counted in the envelope. | Every morning. |
| [`/api/lakes.json`](https://buschbrian.github.io/western-water-dashboard/api/lakes.json) | Natural terminal lakes: surface level and volume with no full level (ADR-118). A separate water type, never part of a reservoir total. | Every morning. |
| [`/api/elevation_history.json`](https://buschbrian.github.io/western-water-dashboard/api/elevation_history.json) | Reviewed reservoir surface elevations above a stated datum (ADR-135, ADR-139). | Every morning. |
| [`/data/precipitation.json`](https://buschbrian.github.io/western-water-dashboard/data/precipitation.json) | Rain and snow accumulated since 1 October at the mountain stations, in inches. Sparse daily indexes distinguish missing days from reported values (ADR-125). | Every morning. |
| [`/data/precipitation_history.json`](https://buschbrian.github.io/western-water-dashboard/data/precipitation_history.json) | Accumulated precipitation from 1991 through the last finished water year at 53 calendar steps. Each year's first integer is the accumulated value; later integers are changes. Add them in order and divide by ten for inches. The seasonal chart compares the same complete station set in every year. | Rebuilt each October. |
| [`/data/soil_moisture.json`](https://buschbrian.github.io/western-water-dashboard/data/soil_moisture.json) | Soil readings and seven-day changes in percentage points at the mountain stations, with frozen readings left out. This is not a comparison with precipitation history (ADR-142). | Every morning. |
| [`/api/river_history.json`](https://buschbrian.github.io/western-water-dashboard/api/river_history.json) and [`/api/soil_moisture_history.json`](https://buschbrian.github.io/western-water-dashboard/api/soil_moisture_history.json) | Daily river values, review status and qualifiers, and the soil-moisture change published for each drainage area per refresh date (ADR-146). | Every morning. |
| [`/data/snow/snowpack-wy2026.json`](https://buschbrian.github.io/western-water-dashboard/data/snow/snowpack-wy2026.json) | The finished 2025–26 snow season, byte for byte as it was served on its last morning; each new water year adds one (ADR-121). | Once a year. |
| [`/data/upstream_index.json`](https://buschbrian.github.io/western-water-dashboard/data/upstream_index.json) | For each reservoir, the published reservoirs and snow-measuring sites whose points sit on land that drains to it, keyed by the same station identifier the storage payload uses (ADR-077). An upstream set names water on land above a dam. It is not an operations claim. | When the roster or the snow network changes. |

All files carry a structure version. Failure behavior is conservative everywhere: if one provider request fails, the last good record stays and is marked late; a broadly failed refresh does not replace the last published file; an incomplete snow response keeps the last complete file (up to 2% of stations may be absent, named and counted in the payload, before a snow day is refused).

Two encoding notes for consumers. `snowpack.json` publishes the water-year calendar once (`series_dates`) and each site lists its days as positions into it — a position absent from a site's list means "no row for that day", which is a different fact from a row whose value is `null`. And every file answers conditional requests: GitHub Pages serves an `ETag`, so a client that revalidates (`cache: "no-cache"` in a browser) pays a 304 rather than the whole payload when nothing changed — which is how the dashboard itself fetches.

The precipitation history includes every finished year since 1991; the snow comparison uses 1991–2020. Mountain-station measurements are not averages over every part of a drainage area. Full field definitions and decoding examples are on the [Data reference](https://buschbrian.github.io/western-water-dashboard/data.html#precipitation-history-fields).

## Sources

- **Storage observations** — nine providers: Bureau of Reclamation ([RISE API](https://data.usbr.gov/)), USDA Natural Resources Conservation Service ([AWDB API](https://wcc.sc.egov.usda.gov/awdbRestApi/swagger-ui.html)), the U.S. Geological Survey (its modern daily collection, read with a pipeline-only key that never reaches the browser; ADR-098), the California Department of Water Resources ([California Data Exchange Center](https://cdec.water.ca.gov/)), the Colorado Division of Water Resources ([CDSS telemetry](https://dwr.state.co.us/Rest/GET/api/v2/)), Salt River Project, the Montana Department of Natural Resources and Conservation, the U.S. Army Corps of Engineers (the CWMS Data API, Columbia Basin office only; ADR-102), and the Central Arizona Project (Lake Pleasant, one current record a day; ADR-104). Every record names its provider, station identifier, data frequency, data date, and update schedule. The Geological Survey adapter first used the keyless legacy service on purpose ([ADR-080](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-080-build-the-usgs-provider-against-the-keyless-legacy-service-now.md)); [ADR-098](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-098-use-a-pipeline-only-key-for-the-usgs-ogc-service.md) superseded it before that service retired.
- **Full levels** — where the operator that publishes the readings also publishes a full level, that figure is what a percentage divides by (ADR-070), with its citation. Otherwise the U.S. Army Corps of Engineers National Inventory of Dams supplies it, each tied to a position-confirmed dam, chosen as the smallest record figure the water has not been seen above (ADR-072). The Geological Survey publishes no full level of its own, so ADR-070 never fires for it and every one of its denominators comes from the inventory. Candidates held back by disagreements are named with their findings in the committed roster files: California's in `admitted_cdec_reservoirs.json`, Colorado's in `admitted_cdss_reservoirs.json`, the held Geological Survey sites in `admitted_usgs_reservoirs.json`, and one roster file for each other provider (`admitted_rise_`, `admitted_cwms_`, `admitted_srp_`, `admitted_dnrc_`, `admitted_cap_`). A person reviews the `admitted_*.json` files; no job generates them.
- **Drainage areas** — hydrologic units from the USGS Watershed Boundary Dataset. The reviewed polygons are committed and stay the assignment source — which unit a reservoir belongs to is reproducible from a file and never depends on a service — while the outlines readers see are drawn at runtime from hosted copies of the same dataset, quantized to the view.
- **Drought** — the U.S. Drought Monitor's weekly national polygons, downloaded by a checked fetcher that verifies all features describe the same week. The drought severity and coverage index the page shows is not in these files: it is the sum of the cumulative shares, derived in the browser at read time, and it carries no version of its own because the coverage file's `method.version` already governs the shares it reads ([ADR-082](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-082-publish-a-drought-severity-and-coverage-index.md)). An area measured over less than 90% of its land is marked as thinly measured everywhere it appears, and is never excluded from a count.
- **Snow, precipitation and soil moisture** — about 640 verified monitoring sites, each confirmed against full-resolution watershed geometry, with the official 1991–2020 comparison period.

Source values are provisional and can be revised by their publisher.

## Metric definitions

- **Percent full** is current storage divided by the reviewed full level, whose source is named per reservoir. Where no figure exists, the highest observed storage since 2015 is the fallback, and every surface says which basis is in use.
- **Comparisons** are published two ways under `baselines`: `climate` is the standard 1991–2020 period, built once from the providers' full records and committed as `normals.json`, and `recent` is every year this site collects (2015 onward). Each carries `sample_years` and `covers_full_period`, and `climate` is `null` for a reservoir younger than the period rather than being filled in from the other. The map opens on the climate period.
- **History rank** compares the current value with observations near the same date in prior years; the current year is not ranked against itself. It always uses the years this site collects, whichever comparison period is selected, because a percentile needs the whole population rather than one median — the methods page states this.
- **Change** is reported over 7, 30, and 365 days where the source frequency supports it — a monthly source cannot support a meaningful 7-day change — and names its actual reference date and elapsed days.
- **Freshness** is per reservoir: daily sources are late after two days, month-end sources after 45. A reservoir past sixty days without a reading is withdrawn entirely and stated in the payload's `withdrawn` notices, which carry no measurement and are keyed by station (ADR-126). A reviewed hold is a four-field notice in the same place, never a measurement (ADR-115). A reading a person has reviewed as false is excluded, never repaired (ADR-116).
- **Drainage-area percentages** are full-level weighted — `sum(current storage) / sum(full level)` — and describe only the reservoirs this dashboard tracks, never all water in a basin.

## Geographic scope

The scope follows where water goes, not a longitude box: hydrologic regions 14 through 18 — the Colorado River, Great Basin, Pacific Northwest and California systems — covering eleven states with **75 six-digit basins**, offered alongside 44 four-digit subregions and five two-digit regions. The drought page offers one level further in, the eight-digit subbasins, because the coverage method answers there and storage and snow do not (ADR-088). A reservoir is assigned to its drainage area from its reviewed dam or outlet point; a county is assigned from the published waterbody point instead, deliberately, because Glen Canyon Dam is in Arizona and Lake Powell is not. Both rules are stated in the payload envelope. Location and scope are separate recorded facts (`in_utah`, `intersects_utah`, `huc6`).

## Using the API

```js
const response = await fetch("https://buschbrian.github.io/western-water-dashboard/api/reservoirs.json");
if (!response.ok) throw new Error(`Request failed: ${response.status}`);
const data = await response.json();
console.log(data.reservoirs);
```

```python
import requests

response = requests.get(
    "https://buschbrian.github.io/western-water-dashboard/api/reservoirs.json",
    timeout=30,
)
response.raise_for_status()
data = response.json()
```

Plain browser access works too — the paths are static files on GitHub Pages. The [data page](https://buschbrian.github.io/western-water-dashboard/data.html) lists complete field definitions for every file and the terms of use.
