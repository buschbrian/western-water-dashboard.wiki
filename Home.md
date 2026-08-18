# Utah Water Dashboard

**Live site:** https://buschbrian.github.io/utah-reservoir-dashboard/

A public dashboard for water conditions in Utah and the connected Colorado River and Great Basin drainage areas: what is stored in the reservoirs, how much snow is in the mountains, and how much of the land is in drought. It combines official storage observations from the Bureau of Reclamation and the Natural Resources Conservation Service with traceable capacity figures, twelve months of history, mountain snowpack, and weekly U.S. Drought Monitor context — refreshed every morning and published as both a dashboard and a free public data API.

## The surfaces

| Page | What it shows |
|---|---|
| [Utah Reservoir Storage](https://buschbrian.github.io/utah-reservoir-dashboard/) | Every tracked reservoir on an ArcGIS map — sized by capacity, colored by percent full, with filters, a month slider, a choice of comparison period, and a sortable table with CSV export. |
| [Utah Storage Charts](https://buschbrian.github.io/utah-reservoir-dashboard/overview.html) | A weekly "what moved" digest, a cross-filtered ArcGIS Charts workspace, and an accessible exact-value table. |
| [Utah Snowpack](https://buschbrian.github.io/utah-reservoir-dashboard/snow.html) | Water stored in mountain snow at 217 measurement sites, against the 1991–2020 normal, opening on the season's peak. |
| [Utah Drought](https://buschbrian.github.io/utah-reservoir-dashboard/drought.html) | The U.S. Drought Monitor's weekly map by drainage area, drawn over terrain, beside the reservoir storage that drains each one. |
| [Methods and sources](https://buschbrian.github.io/utah-reservoir-dashboard/methods.html) | Where every number comes from and how each value is worked out. |
| [Public data API](https://buschbrian.github.io/utah-reservoir-dashboard/data.html) | Stable JSON paths, complete field definitions, and code examples. |

## Where to go in this wiki

- **[[Using the Dashboard]]** — a reader's guide to the map, charts, filters, shareable links, and keyboard access.
- **[[Data and Public API]]** — sources, metric definitions, refresh behavior, and the published JSON files.
- **[[Architecture]]** — how the application is built: ArcGIS Maps SDK 5.1, Calcite 5, TypeScript, and the rules that hold it together.
- **[[Data Pipeline and Deployment]]** — the daily Python refresh, the snow and drought pipelines, and the GitHub Actions workflows.
- **[[Development Guide]]** — quick start, commands, tests, and the conventions contributors must not break.
- **[[Architecture Decision Records]]** — the full ADR index and why the history is immutable.
- **[[Lessons Learned]]** — what went wrong more than once while building this with agentic AI, and what stopped it.
- **[[FAQ]]** — Lake Powell, grey circles, late data, and other common questions.

## Project principles, in one paragraph

The data is fetched at runtime and never bundled, so the daily refresh commit *is* the deploy. Color comes from one class table shared by every renderer, legend, chart, and filter. All visible text is Simplified Technical English, enforced by tests. The map runs without an API key and refuses credential challenges. Every published reservoir is reachable by keyboard. Every comparison names the years it came from and how many of them there were, and two shares with different denominators are never subtracted into a single figure. And when a decision changes, the old decision record is not rewritten — a new one supersedes it, because the history is the point.

## Who makes what

The judgment is human; most of the typing is not. All of the UI/UX design, the geographic decisions (what is in scope, how reservoirs are assigned to drainage areas, what each map draws and at what level), and the visualization design (colour ramps, class bands, symbol composition, label placement, chart forms) are human-made. Most of the JavaScript/TypeScript and Python that implements those decisions is written with agentic AI, and every change lands through human review, the test suites, and the decision records. **[[Lessons Learned]]** is the candid record of how that division of labor works in practice — including what went wrong.
