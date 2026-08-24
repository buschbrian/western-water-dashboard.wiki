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
| [`/data/upstream_index.json`](https://buschbrian.github.io/western-water-dashboard/data/upstream_index.json) | For each reservoir, the published reservoirs and snow-measuring sites whose points sit on land that drains to it, keyed by the same station identifier the storage payload uses (ADR-077). An upstream set names water on land above a dam. It is not an operations claim. | When the roster or the snow network changes. |

All files carry a structure version. Failure behavior is conservative everywhere: if one provider request fails, the last good record stays and is marked late; a broadly failed refresh does not replace the last published file; an incomplete snow response keeps the last complete file (up to 2% of stations may be absent, named and counted in the payload, before a snow day is refused).

Two encoding notes for consumers. `snowpack.json` publishes the water-year calendar once (`series_dates`) and each site lists its days as positions into it — a position absent from a site's list means "no row for that day", which is a different fact from a row whose value is `null`. And every file answers conditional requests: GitHub Pages serves an `ETag`, so a client that revalidates (`cache: "no-cache"` in a browser) pays a 304 rather than the whole payload when nothing changed — which is how the dashboard itself fetches.

## Sources

- **Storage observations** — five providers: Bureau of Reclamation ([RISE API](https://data.usbr.gov/)), USDA Natural Resources Conservation Service ([AWDB API](https://wcc.sc.egov.usda.gov/awdbRestApi/swagger-ui.html)), the U.S. Geological Survey ([daily-values service](https://waterservices.usgs.gov/nwis/dv/), parameter 00054), the California Department of Water Resources ([California Data Exchange Center](https://cdec.water.ca.gov/)), and the Colorado Division of Water Resources ([CDSS telemetry](https://dwr.state.co.us/Rest/GET/api/v2/)). Every record names its provider, station identifier, data frequency, data date, and update schedule. The Geological Survey adapter is built against the keyless legacy endpoint by decision, and that service is documented to retire in early 2027 — the migration is named debt with a date ([ADR-080](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-080-build-the-usgs-provider-against-the-keyless-legacy-service-now.md)).
- **Full levels** — where the operator that publishes the readings also publishes a full level, that figure is what a percentage divides by (ADR-070), with its citation. Otherwise the U.S. Army Corps of Engineers National Inventory of Dams supplies it, each tied to a position-confirmed dam, chosen as the smallest record figure the water has not been seen above (ADR-072). The Geological Survey publishes no full level of its own, so ADR-070 never fires for it and every one of its denominators comes from the inventory. Candidates held back by disagreements are named with their findings in the committed roster files: California's in `admitted_cdec_reservoirs.json`, Colorado's in `admitted_cdss_reservoirs.json`, and the four held Geological Survey sites in `admitted_usgs_reservoirs.json`.
- **Drainage areas** — hydrologic units from the USGS Watershed Boundary Dataset. The reviewed polygons are committed and stay the assignment source — which unit a reservoir belongs to is reproducible from a file and never depends on a service — while the outlines readers see are drawn at runtime from hosted copies of the same dataset, quantized to the view.
- **Drought** — the U.S. Drought Monitor's weekly national polygons, downloaded by a checked fetcher that verifies all features describe the same week. The drought severity and coverage index the page shows is not in these files: it is the sum of the cumulative shares, derived in the browser at read time, and it carries no version of its own because the coverage file's `method.version` already governs the shares it reads ([ADR-082](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-082-publish-a-drought-severity-and-coverage-index.md)). An area measured over less than 90% of its land is marked as thinly measured everywhere it appears, and is never excluded from a count.
- **Snow** — 637 verified monitoring sites, each confirmed against full-resolution watershed geometry, with the official 1991–2020 comparison period.

Source values are provisional and can be revised by their publisher.

## Metric definitions

- **Percent full** is current storage divided by the reviewed full level, whose source is named per reservoir. Where no figure exists, the highest observed storage since 2015 is the fallback, and every surface says which basis is in use.
- **Comparisons** are published two ways under `baselines`: `climate` is the standard 1991–2020 period, built once from the providers' full records and committed as `normals.json`, and `recent` is every year this site collects (2015 onward). Each carries `sample_years` and `covers_full_period`, and `climate` is `null` for a reservoir younger than the period rather than being filled in from the other. The map opens on the climate period.
- **History rank** compares the current value with observations near the same date in prior years; the current year is not ranked against itself. It always uses the years this site collects, whichever comparison period is selected, because a percentile needs the whole population rather than one median — the methods page states this.
- **Change** is reported over 7, 30, and 365 days where the source frequency supports it — a monthly source cannot support a meaningful 7-day change — and names its actual reference date and elapsed days.
- **Freshness** is per reservoir: daily sources are late after two days, month-end sources after 45. A reservoir past sixty days without a reading is withdrawn entirely and stated in the payload's `withdrawn` notices, which carry no measurement.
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
