# Data and Public API

The dashboard publishes the same checked JSON files it reads. The stable API paths are copies made during the site build — not separate datasets — so anything the site can show, you can fetch. The [data page](https://buschbrian.github.io/utah-reservoir-dashboard/data.html) documents every field; this page is the orientation.

## Published files

| File | Contents | Refresh |
|---|---|---|
| [`/api/reservoirs.json`](https://buschbrian.github.io/utah-reservoir-dashboard/api/reservoirs.json) | Current storage, changes, weekly comparisons, 12-month histories, provider details, drainage-area assignments. | Every morning. |
| [`/api/snowpack.json`](https://buschbrian.github.io/utah-reservoir-dashboard/api/snowpack.json) | Daily site readings and drainage-area summaries for the water year, against the 1991–2020 climate period. | Every morning, independently of reservoirs. |
| [`/data/drought/usdm-huc6.json`](https://buschbrian.github.io/utah-reservoir-dashboard/data/drought/usdm-huc6.json) | Share of each drainage area's land in each U.S. Drought Monitor class, with map week and release date. | When the weekly polygons are downloaded. |
| [`/data/drought/usdm-current.geojson`](https://buschbrian.github.io/utah-reservoir-dashboard/data/drought/usdm-current.geojson) | The monitor's current national D0–D4 polygons, verified to describe one week. | Weekly. |
| [`/api/reference.json`](https://buschbrian.github.io/utah-reservoir-dashboard/api/reference.json) | Reviewed full levels, dam-point evidence, Utah boundary, and the drainage-area roster — each area's code, name, and states, with the hydrologic level the scope is expressed at. No drainage geometry: the maps draw outlines from the hosted Watershed Boundary Dataset, which took this file from 1,001 KB to 21 KB. | When reviewed source data changes. |

All files carry a structure version. Failure behavior is conservative everywhere: if one provider request fails, the last good record stays and is marked late; a broadly failed refresh does not replace the last published file; an incomplete snow response keeps the last complete file (up to 2% of stations may be absent, named and counted in the payload, before a snow day is refused).

Two encoding notes for consumers. `snowpack.json` publishes the water-year calendar once (`series_dates`) and each site lists its days as positions into it — a position absent from a site's list means "no row for that day", which is a different fact from a row whose value is `null`. And every file answers conditional requests: GitHub Pages serves an `ETag`, so a client that revalidates (`cache: "no-cache"` in a browser) pays a 304 rather than the whole payload when nothing changed — which is how the dashboard itself fetches.

## Sources

- **Storage observations** — Bureau of Reclamation ([RISE API](https://data.usbr.gov/)) and USDA Natural Resources Conservation Service ([AWDB API](https://wcc.sc.egov.usda.gov/awdbRestApi/swagger-ui.html)).
- **Capacity** — U.S. Army Corps of Engineers National Inventory of Dams for Reclamation sites, committed in `capacities.json`; each capacity is tied to a position-confirmed dam. AWDB sites use the provider's reservoir metadata.
- **Drainage areas** — six-digit hydrologic units from the USGS Watershed Boundary Dataset. The reviewed polygons are committed in `huc6.geojson`, which stays the assignment source — which unit a reservoir belongs to is reproducible from a file and never depends on a service — while the outlines readers see are drawn at runtime from Esri Living Atlas copies of the same dataset, quantized to the view.
- **State boundary** — the Utah Geospatial Resource Center's maintained Utah State Boundary, committed in `utah-boundary.geojson`; it drives both the map mask and point-in-state classification.
- **Drought** — the U.S. Drought Monitor's weekly national polygons, downloaded by a checked fetcher that verifies all features describe the same week.
- **Snow** — 217 verified monitoring sites, with the official 1991–2020 comparison period.

Every reservoir record names its provider, station or item identifier, data frequency, data date, capacity source, and the point used for drainage-area assignment. Source values are provisional and can be revised by their publisher.

## Metric definitions

- **Percent full** is current storage divided by capacity; where capacity is unavailable, the highest observed storage since 2015 is the fallback full level.
- **Normal for this week** is the median observation within seven days of the same calendar date, across a period the reader chooses. Both are published on every reservoir under `baselines`: `climate` is the standard 1991–2020 period, built once from the providers' full records and committed as `normals.json`, and `recent` is every year this site collects. Each carries `sample_years` and `covers_full_period`, and `climate` is `null` for a reservoir younger than the period rather than being filled in from the other. The map opens on the climate period.
- **History rank** compares the current value with observations near the same date in prior years; the current year is not ranked against itself. It always uses the years this site collects, whichever comparison period is selected, because a percentile needs the whole population rather than one median — the methods page states this.
- **Change** is reported over 7, 30, and 365 days where the source frequency supports it — a monthly source cannot support a meaningful 7-day change.
- **Freshness** is per reservoir: daily sources are late after two days, month-end sources after 45.
- **Drainage-area and statewide percentages** are capacity-weighted — `sum(current storage) / sum(full level)` — and describe only the reservoirs this dashboard tracks, never all water in a basin. The reservoir count and combined full level are always shown beside the percentage.

## Geographic scope

A drainage area is in scope when it intersects Utah *and* belongs to the Colorado River or Great Basin systems (hydrologic regions 14, 15, 16). Region 17 is excluded because it drains to the Columbia — which is why Upper Snake and its Idaho reservoirs are absent. Fourteen areas qualify. A reservoir is assigned to its drainage area by its dam or outlet point, not the middle of the lake; cross-border Bear Lake and Meeks Cabin count as Utah waterbodies because their reviewed footprints reach the state. Location and scope are separate recorded facts (`in_utah`, `intersects_utah`, `huc6`).

## Using the API

```js
const response = await fetch("https://buschbrian.github.io/utah-reservoir-dashboard/api/reservoirs.json");
if (!response.ok) throw new Error(`Request failed: ${response.status}`);
const data = await response.json();
console.log(data.reservoirs);
```

```python
import requests

response = requests.get(
    "https://buschbrian.github.io/utah-reservoir-dashboard/api/reservoirs.json",
    timeout=30,
)
response.raise_for_status()
data = response.json()
```

Plain browser access works too — the paths are static files on GitHub Pages. The [data page](https://buschbrian.github.io/utah-reservoir-dashboard/data.html) lists complete field definitions for every file and the terms of use.
