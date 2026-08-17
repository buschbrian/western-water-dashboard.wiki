# Architecture

One typed ArcGIS application with two primary surfaces, three compatibility redirects, one frozen source oracle, and one Python pipeline.

## The shape of the project

| Path | Role |
|---|---|
| `index.html`, `modern.html` + `src/` | Primary application — ArcGIS Maps SDK for JavaScript 5.1 map components with Calcite 5, in strict TypeScript. `modern.html` is a stable alias. |
| `overview.html` + `src/overview*` | ArcGIS Charts data workspace and its shared filter model. |
| `snow.html` + `src/snow*` | Snowpack view: seasonal curves, snow map, per-site season cards. |
| `drought.html` + `src/drought*` | Drought view: weekly U.S. Drought Monitor coverage by drainage area. |
| `methods.html`, `data.html` | Methods/sources page and public API documentation. |
| `legacy/index.html`, `maplibre/index.html`, `explore.html` | Compatibility redirects from retired implementations ([ADR-031](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-031-retire-comparison-implementations-and-redirect-their-urls.md)); `public/retired-route.js` translates saved URL state. |
| `shared/reservoir-viz.js` | Frozen source-only color-table owner and test oracle. Never published, never loaded in a browser. |
| `refresh_reservoirs.py`, `refresh_snowpack.py`, `huc.py` | The Python data pipeline — see [[Data Pipeline and Deployment]]. |

The build is Vite; unit tests are Vitest; browser smoke tests are Playwright; the pipeline tests are pytest.

## Notable SDK usage

- **Map components, not widgets.** The app uses the ArcGIS 5.1 web components (`arcgis-*`) with Calcite 5. `@arcgis/core/widgets/*` imports fail the build by an architecture test — widgets are deprecated in 5.0 and removed in 6.0.
- **One client-side FeatureLayer, one composed CIM symbol.** Each reservoir is a single feature whose symbol composes the capacity ring, proportional storage fill, dashed late-reading accent, and shadow from the same tested radii and class colors. The renderer converts CSS pixels to points at its boundary, and a `UniqueValueRenderer` avoids the 8-stop limit that silently truncated a color ramp on a visual variable.
- **Filters are effects, not deletions.** Excluded reservoirs dim and stay selectable; the panel reports how many of how many are shown.
- **A keyless basemap chain.** The map runs anonymously by policy ([ADR-004](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-004-no-api-key-and-refuse-credential-challenges.md)): an installed auth policy refuses credential challenges, and basemap candidates are verified with `loadAll()` — a style answering 401 is an ordinary candidate failure, not a "success" onto a blank frame. The chain prefers the canvas that matches the current theme and falls through to a plain background with a visible notice rather than a sign-in dialog.
- **Charts from the app's own theme.** The overview's six ArcGIS Charts read the app's CSS custom properties (not the SDK defaults, not stock Calcite) and re-apply them when the theme flips.

## The load-bearing rules

1. **Runtime data is copied, never bundled** ([ADR-002](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-002-data-is-copied-never-bundled.md)). `reservoirs.json` is rewritten every morning and that commit is the deploy. The build copies it; nothing imports it; the deploy workflow fails if the payload appears in a JavaScript bundle.
2. **Color has one source of truth** ([ADR-008](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-008-one-class-break-table.md)). Breaks, colors, and labels live in one class table; renderers, legends, charts, and filters are generated from it, and a unit test holds the typed port to the frozen oracle value for value.
3. **The frozen oracle is not a runtime.** `shared/reservoir-viz.js` exists to be tested against, in a `node:vm` sandbox — so tests never depend on today's numbers, because a test asserting a literal percentage would turn the build red on a morning when no code changed, and a red build freezes the published numbers.
4. **Retired routes preserve bookmarks, not runtimes** ([ADR-031](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-031-retire-comparison-implementations-and-redirect-their-urls.md)). The old ArcGIS 4.34, MapLibre, and overview URLs are small accessible redirects that translate saved link state and load none of the old engines.
5. **A public page never asks for ArcGIS credentials.** Secured resources fail promptly and fall back.
6. **Visible text is Simplified Technical English** ([ADR-006](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-006-simplified-technical-english.md)), enforced by tests that also read `aria-label`s and live regions.
7. **Accessibility is a gate** ([ADR-036](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-036-accessibility-is-a-gate-and-a-measured-content-policy.md)). axe-core runs over every page at every tested width on every browser-suite run, at WCAG 2.1 AA. The content policy was written from a measurement of what the pages actually request, not from what a service's documentation claims.
8. **A borrowed line never draws over the subject** ([ADR-042](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-042-sink-the-basemaps-reference-layers-below-the-data.md)). A basemap is two stacks: `baseLayers` draw below everything and `referenceLayers` draw *above* every operational layer. A boundary in that second stack lands on the data whatever order the operational layers are in, so they are moved beneath this project's own on every map and every basemap swap.
9. **Every comparison names the years it came from** ([ADR-041](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-041-let-the-reader-choose-the-comparison-period.md)). Two normals are published per reservoir — the standard 1991–2020 climate period and the years this site collects — and no figure appears without its period and the number of years behind it.
10. **Two shares with different denominators are never subtracted** ([ADR-046](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-046-never-subtract-shares-with-different-denominators.md)). A share of land minus a share of reservoir capacity is not a quantity. Such a difference may rank rows and set the length of a line; it may not be printed as a number or given a baseline.

## Resilience patterns

**Anything that can wait forever has a deadline.** Runtime fetches go through one fetch module with timeouts; the basemap chain has its own; the chart render races an SDK event that has been observed never to arrive against a timer. Every loading state has a terminal state — a spinner that cannot resolve is an error nobody is being told about.

**Readiness is observable.** Application surfaces publish `window.__dashboardReady`, where each field reports exactly one fact (reservoir count drawn, symbols held by the renderer, basemap degraded, and so on). Fields are added, never removed — two fields reading the same expression once let a whole map layer be deleted without a test noticing.

**URL state is the view.** One filter-and-selection state object drives the map, the reservoir list, the table, and the address bar together; history is replaced rather than pushed, because the address bar describes the view, not how the reader got there.

## Why it looks the way it does

Cartography has its own set. Every map opens on the Oceans style ([ADR-033](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-033-open-every-map-on-the-oceans-basemap.md)); label size and scale follow containment down a ladder from states to counties ([ADR-035](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-035-a-label-ladder-tied-to-containment.md)); storage is drawn with a sequential Crameri ramp and snow with a separate one, so no colour appears in two class tables ([ADR-032](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-032-one-colour-language-per-map-across-pages.md), [ADR-038](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-038-split-the-snow-classes-and-move-to-a-scientific-colour-map.md), [ADR-039](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-039-draw-percent-full-with-a-sequential-ramp.md)); the drought map is shaded by a public no-key hillshade multiplied *above* the classes, so the Drought Monitor's published palette keeps its own hue ([ADR-043](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-043-shade-thematic-fills-from-above-with-a-no-key-hillshade.md)); and the zoom envelope runs from about 1:18,500,000 to 1:9,000, tight enough that a Utah dashboard cannot be zoomed out to the continent ([ADR-044](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-044-the-view-envelope-is-the-views-own.md)).

The decisions with visible consequences each have a record: equal 20-point storage bands on a colorblind-safe red-to-blue ramp ([ADR-028](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-028-use-equal-bands-and-a-colorblind-safe-ramp.md)), map geography derived from the drainage-area polygons themselves ([ADR-017](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-017-map-geography-comes-from-the-drainage-areas.md)), fixed CSS-pixel symbol sizes with each drainage area labeled below the reservoirs ([ADR-027](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-027-use-css-pixels-for-map-symbols-and-opening-labels.md), [ADR-030](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-030-draw-drainage-area-names-below-reservoirs.md)), and snow on a view of its own ([ADR-021](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-021-snow-telemetry-goes-on-a-view-of-its-own.md)). The full index is in [[Architecture Decision Records]].
