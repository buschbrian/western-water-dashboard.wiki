# Western Water Dashboard

**Live site:** https://buschbrian.github.io/western-water-dashboard/

A public dashboard for water conditions across the American West: what is stored in the reservoirs, how much snow is in the mountains, and how much of the land is in drought. It follows five hydrologic regions (14–18) across eleven states — the Colorado River, Great Basin, Pacific Northwest and California systems — drawing 75 basins or 44 larger subregions, reading a reviewed western reservoir roster from nine providers, and measuring snow, precipitation and soil moisture at about 640 mountain sites. It also follows daily river flow at reviewed gauges and the natural terminal lakes. Counts that move with provider reporting are read from the runtime payloads rather than written into the code. This wiki was last brought up to date on 2026-11-02 (application version 1.2.0); the repository's `docs/architecture/` is the authority if the two ever differ.

## The surfaces

| Page | What it shows |
|---|---|
| [Western Reservoir Storage](https://buschbrian.github.io/western-water-dashboard/) | Every published reservoir on an ArcGIS map — sized by full level, colored by percent full, with place filters running State to County to Area size to one hydrologic tier, a month slider, a choice of comparison period, and a sortable table with CSV export. |
| [Western Storage Charts](https://buschbrian.github.io/western-water-dashboard/overview.html) | A weekly "what moved" digest, a cross-filtered ArcGIS Charts workspace, and an accessible exact-value table. |
| [Reservoir Details](https://buschbrian.github.io/western-water-dashboard/reservoir.html?name=Lake%20Powell) | One reservoir at a time: its reading, both comparison periods with their sample sizes, twelve months of history, provenance, and a CSV download. Every published reservoir has one, linked from the map's details panel. |
| [Western Snowpack](https://buschbrian.github.io/western-water-dashboard/snow.html) | Water stored in mountain snow at about 640 measurement sites, against the 1991–2020 normal. It keeps the finished season and opens the new one honestly (ADR-121). |
| [Western Precipitation](https://buschbrian.github.io/western-water-dashboard/precipitation.html) | Rain and snow caught at the same mountain sites in the last days and since 1 October, compared with every year since 1991, with the week's change in soil moisture (ADR-125, ADR-130, ADR-142). |
| [Western Drought](https://buschbrian.github.io/western-water-dashboard/drought.html) | The U.S. Drought Monitor's weekly map by drainage area, drawn over terrain, beside the reservoir storage that drains each one — and how each area moved since last week. |
| [River Flow](https://buschbrian.github.io/western-water-dashboard/rivers.html) | Daily mean flow at reviewed river gauges, with the review status of every value. Natural gauges are compared with the survey's day-of-year percentiles (ADR-136, ADR-144). |
| [Terminal Lakes](https://buschbrian.github.io/western-water-dashboard/lakes.html) | Natural lakes with no outlet: surface level and volume, with no dam and no full level (ADR-112, ADR-119). Reached from the methods and data pages, not the header bar. |
| [Drought on the Ground](https://buschbrian.github.io/western-water-dashboard/landscape.html) | Photographs of the western drought, read beside the measurements on the drought and storage pages. |
| [Story View](https://buschbrian.github.io/western-water-dashboard/story.html) | One figure sized for a story to embed: precipitation at the snow sites, or the water stored above a reservoir (ADR-128). |
| [Methods and sources](https://buschbrian.github.io/western-water-dashboard/methods.html) | Where every number comes from and how each value is worked out. |
| [Public data API](https://buschbrian.github.io/western-water-dashboard/data.html) | Stable JSON paths, complete field definitions, and code examples. |
| [For reporters](https://buschbrian.github.io/western-water-dashboard/reporters.html) | Citation, reading dates, comparison limits, and guidance for publishing charts or screenshots. |

The [November 2 corrections](https://github.com/buschbrian/western-water-dashboard/pull/112) are live: reviewed storage exclusions, matching filter and place labels, river navigation and summaries, clearer Powell/Mead and share figures, the reporter guide, and precipitation documentation. A disputed provider reading can leave a reservoir marked late at its last accepted reading; it does not authorize an estimated replacement.

## Where to go in this wiki

- **[[Using the Dashboard]]** — a reader's guide to the map, charts, per-reservoir pages, filters, shareable links, and keyboard access.
- **[[Data and Public API]]** — sources, metric definitions, refresh behavior, and the published JSON files.
- **[[Architecture]]** — how the application is built: ArcGIS Maps SDK 5.1, Calcite 5, TypeScript, and the rules that hold it together.
- **[[Data Pipeline and Deployment]]** — the daily Python refresh, the snow and drought pipelines, and the GitHub Actions workflows.
- **[[Development Guide]]** — quick start, commands, tests, and the conventions contributors must not break.
- **[[Architecture Decision Records]]** — the full ADR index and why the history is immutable.
- **[[Lessons Learned]]** — what went wrong more than once while building this with agentic AI, and what stopped it.
- **[[FAQ]]** — Lake Powell, Lake Mead, grey circles, late data, and other common questions.

## Project principles, in one paragraph

The data is fetched at runtime and never bundled, so the daily refresh commit *is* the deploy. Color comes from one class table shared by every renderer, legend, chart, and filter. All visible text is Simplified Technical English, enforced by tests. The map runs without an API key and refuses credential challenges. Every published reservoir is reachable by keyboard and has a page of its own. Every comparison names the years it came from and how many of them there were, and two shares with different denominators are never subtracted into a single figure. And when a decision changes, the old decision record is not rewritten — a new one supersedes it, because the history is the point.

## Who makes what

The judgment is human; most of the typing is not. All of the UI/UX design, the geographic decisions (what is in scope, how reservoirs are assigned to drainage areas, what each map draws and at what level), and the visualization design (colour ramps, class bands, symbol composition, label placement, chart forms) are human-made. Most of the JavaScript/TypeScript and Python that implements those decisions is written with agentic AI, and every change lands through human review, the test suites, and the decision records. **[[Lessons Learned]]** is the candid record of how that division of labor works in practice — including what went wrong.
