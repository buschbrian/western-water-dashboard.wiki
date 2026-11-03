# Development Guide

What you need to build, test, and change the dashboard without breaking the rules the tests enforce. The repo's [`CLAUDE.md`](https://github.com/buschbrian/western-water-dashboard/blob/main/CLAUDE.md) / [`AGENTS.md`](https://github.com/buschbrian/western-water-dashboard/blob/main/AGENTS.md) carry the same conventions for coding agents. `AGENTS.md` is a routing layer: it sends you to the nearest scoped `AGENTS.md`, to `docs/architecture/`, and to the procedure skills in `.claude/skills/`.

## Quick start

Requirements: Node.js 26, Python 3.12 or newer for the pipeline (CI runs 3.14), and a Chrome or Chromium that Playwright can drive for smoke tests.

```bash
npm ci
npm run dev          # Vite opens the storage map; /overview.html for charts
```

The map needs network access for basemap services; stored reservoir data still loads when those services do not answer.

## Commands

Pick the smallest target that can fail on your change; run `verify:browser` for anything a browser renders, because layout, visible text, layers, URL state and console errors are invisible to the other targets.

| Command | Purpose |
|---|---|
| `npm run verify:fast` | Typecheck and the Vitest unit suite — the inner loop. |
| `npm run verify:frontend` | Adds the ArcGIS 5.1 bundle budget and a production build of `dist/`. |
| `npm run verify:pipeline` | pytest for pipeline, sources, geography and measurement, and the committed drought-pair check. |
| `npm run verify:worker` | The question service's own typecheck and tests. |
| `npm run verify:browser` | Builds, runs the redirect and page smoke suites with axe-core at 1280, 390 and 360 pixels, then runs the hosted-service-outage suite. |
| `npm run verify:all` | Everything above, in order — before a cross-cutting merge. |
| `python refresh_reservoirs.py --dry-run` | Validate a data refresh without writing. |
| `python tools/build_normal_baselines.py --missing` | Build only the missing committed 1991–2020 normals (`--only` resumes an interrupted run; six concurrent workers finish a roster addition in minutes). Deliberately not part of any build. |
| `node tools/audit-transfer.mjs` | Per-page request, byte, and host audit against a built `dist/`. The measurement the content policy is written from. |

The individual steps (`npm run typecheck`, `npm test`, `npm run budget:sdk`, `npm run build`, `node tests/smoke.mjs`, `node tests/smoke-modern.mjs`) all still exist and are what the targets compose.

The smoke tests take `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` — a machine with Google Chrome does not need a second Chromium:

```bash
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" node tests/smoke.mjs
```

## Conventions the tests will fail you for breaking

- **Simplified Technical English in all visible text** — including `aria-label`s and live regions. Never `af`, `stale`, `cadence`, `RISE`, `AWDB`, `CDEC`, `CDSS`, `USGS`, `NWIS`; always "acre-feet", "late data", "update schedule", "Bureau of Reclamation", "Natural Resources Conservation Service", "U.S. Geological Survey", "California Department of Water Resources", "Colorado Division of Water Resources". Sentences stay under 25 words. The browser suite reads the rendered text, shadow roots included, so a Calcite label is checked too.
- **Color comes from one table.** Never write a break, color, or label anywhere but the class table; generate from it.
- **Never import runtime data.** `reservoirs.json` is fetched, and the deploy fails if it appears in a bundle.
- **No `@arcgis/core/widgets/*`**, no package-wide component imports, no second Calcite installation — an architecture test fails the build on each.
- **Never hand-edit a generated file.** `data/generated-files.json` lists every generated path and its writer, and `tests/test_generated_files.py` holds that table true. Change the writer and run it. The `admitted_*.json` rosters are the exception: a person edits them, and every waiver needs a stated reason.
- **Don't change a published method by accident.** A change to what a number means needs `METHOD_VERSION`, a normals rebuild and an ADR; a change to a field's shape needs a schema version. They are not interchangeable.
- **Don't edit accepted ADRs.** Add a new record and mark the old one superseded; only status changes after acceptance.
- **Tests must not depend on today's numbers.** Compare against the frozen oracle or the current payload, never a literal from the daily feed.
- **Readiness fields each report one fact.** Add fields to `window.__dashboardReady` and never remove one while the behaviour it reports still exists — but a field is a verification seam, not public API, so a retired control takes its field with it ([ADR-090](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-090-remove-retired-readiness-fields-with-the-controls.md)).
- **A comparison names its period.** Every figure measured against earlier years shows which years and how many. A comparison may fall back to the other period when a reservoir cannot answer, and must say so in the same sentence.
- **One drainage-area control per page**, and the three maps ask the place question in one order: State, County, Area size, then the tier that size names ([ADR-091](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-091-order-drought-place-filters-from-state-to-area.md), [ADR-094](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-094-order-snowpack-place-controls-and-separate-site-options.md), [ADR-095](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-095-order-storage-map-place-filters-from-state-to-area.md)). Snowpack omits County for a documented identity reason; the Storage charts keep the older nested menus on purpose. A control that changes every figure never shares a row with one that changes only a table.
- **Type comes from the ladder, not from a literal.** `--app-section-heading`, `--app-group-heading`, `--app-control-label` and `--app-control-text` are set once in `app.css` and used on every page. A `calcite-label` paints its text in its own shadow root, so a `font-size` on the host is never read — set `--calcite-font-size-relative-base` beside `--calcite-select-font-size`, or shrinking the label shrinks the control.
- **Never subtract two shares with different denominators.** A share of land minus a share of reservoir capacity is not a quantity. It may rank rows and set a line's length; it may not be printed or given a baseline.
- **A basemap has two layer stacks.** `basemap.referenceLayers` draw above every operational layer, so anything added to a map must sink them (`sinkBasemapReferenceLayers`) and must not assume operational index 0 is the bottom.
- **Never fetch geometry into the browser to colour something.** Drainage outlines come from the hosted Watershed Boundary Dataset; a map colouring areas by this project's own numbers uses a unique-value renderer keyed on the area code.
- **The maps draw the level the payload declares.** No client file names a hydrologic level — the scope arrives as `{ level, areas }`, and the code attribute is `watershedCodeField(level)`, never a literal `"huc6"`. A literal matches nothing the moment a scope publishes at another level, and the failure is a blank hover and a grey map, not an error.
- **Measure payload cost gzipped, never raw.** GitHub Pages compresses the JSON; a raw byte count overstates what a reader pays by several times. Runtime fetches use `cache: "no-cache"` — revalidate, never serve a stored copy unasked.

## Layout constraints already solved

Regressions here were each found by a failing test or a screenshot — the tests now check them at 1280, 390, and 360 pixels wide (no page may scroll sideways at any of them):

- The title card keeps a 56px right gutter below 640px — the zoom control's lane. A gutter cannot be late; a measured offset can.
- The summary card's height is measured against the legend with a `ResizeObserver`, not capped at a constant.
- Grid/flex children carrying unbreakable controls need `min-width: 0`, or one `<select>` widens the whole page.
- `calcite-navigation` clips instead of scrolling, so an overflowed header amputates controls without widening the page — the smoke test measures each control's box against the viewport.
- A `calcite-sheet` takes its height from `--calcite-sheet-height`; `--calcite-sheet-max-height` only caps it.
- Controls go above the reservoir list, because the list scrolls inside its own box and anything after it hides behind a nested scroller.
- A grid track sized `auto` grows to its longest content. The details panel was `minmax(0, auto) minmax(0, 1fr)` and collapsed to 261px/14px the moment a label had to name a period; labels stack above values now.
- `innerText` returns what CSS transformed. A `text-transform: uppercase` changes the words every test and reader sees, not just how they look.
- A header action that reports state must read it from the surface. One was written as `active` in the template and was lit from first paint whether its panel was open or shut.

## Environment quirks

- **The ArcGIS map canvas can render blank in headless Chromium**, depending on the graphics renderer, even when layers report ready. Smoke tests check runtime state, accessibility, layout and console errors. A screenshot or readiness flag alone cannot establish that every map mark is correct; colour balance, terrain, density and visual hierarchy still need a person in a real browser.
- `requestAnimationFrame` never fires in a hidden browser pane, and `view.hitTest()` never settles there — hover cannot be exercised in that environment.
- `node tools/profile-symbols.mjs` measures symbol and filter cost but requires a real, visible browser window, and refuses to run in CI rather than report a perfect score from a renderer that never drew.
- **Playwright is not in `package.json` on purpose**, so a plain `npm install` prunes it. Restore it with `bash scripts/install-playwright.sh`, the isolated installer CI uses. Use `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` to select an existing system Chrome or Chromium.
- **A loaded hosted `FeatureLayer`'s `source` is truthy and is not a collection** — it is the SDK's internal source object, with no `.at`. Code that wants "the first feature from whatever kind of layer this is" must test for a collection by capability and fall back to `queryFeatures`, which answers from the layer without a render loop.
