# Development Guide

What you need to build, test, and change the dashboard without breaking the rules the tests enforce. The repo's [`CLAUDE.md`](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/CLAUDE.md) / [`AGENTS.md`](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/AGENTS.md) carry the same conventions for coding agents.

## Quick start

Requirements: Node.js 22, Python 3.11+ (pipeline), and a Playwright Chromium for smoke tests.

```bash
npm ci
npm run dev          # Vite opens the storage map; /overview.html for charts
```

The map needs network access for basemap services; stored reservoir data still loads when those services do not answer.

## Commands

| Command | Purpose |
|---|---|
| `npm run dev` | Vite development server. |
| `npm run typecheck` | Strict TypeScript project check. |
| `npm test` | Vitest unit suite. |
| `npm run budget:sdk` | ArcGIS 5.1 bundle size budget. |
| `npm run build` | Typecheck + tests + budget + production build of `dist/`. |
| `python -m pytest tests/ -q` | Pipeline and drainage-area tests, no network needed. |
| `node tests/smoke.mjs` | Compatibility-redirect contract in Chromium. |
| `node tests/smoke-modern.mjs` | Full ArcGIS application smoke test. |
| `python refresh_reservoirs.py --dry-run` | Validate a data refresh without writing. |

Verify before you finish:

```bash
npm run build
python -m pytest tests/ -q
mkdir -p screenshots
node tests/smoke.mjs
node tests/smoke-modern.mjs
```

The smoke tests take `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` — a machine with Google Chrome does not need a second Chromium:

```bash
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" node tests/smoke.mjs
```

## Conventions the tests will fail you for breaking

- **Simplified Technical English in all visible text** — including `aria-label`s and live regions. Never `af`, `stale`, `cadence`, `RISE`, `AWDB`; always "acre-feet", "late data", "update schedule", "Bureau of Reclamation", "Natural Resources Conservation Service".
- **Color comes from one table.** Never write a break, color, or label anywhere but the class table; generate from it.
- **Never import runtime data.** `reservoirs.json` is fetched, and the deploy fails if it appears in a bundle.
- **No `@arcgis/core/widgets/*`**, no package-wide component imports, no second Calcite installation — an architecture test fails the build on each.
- **Don't edit accepted ADRs.** Add a new record and mark the old one superseded; only status changes after acceptance.
- **Tests must not depend on today's numbers.** Compare against the frozen oracle or the current payload, never a literal from the daily feed.
- **Readiness fields are add-only.** `window.__dashboardReady` fields each report one fact; never remove one.

## Layout constraints already solved

Regressions here were each found by a failing test or a screenshot — the tests now check them at 1280, 390, and 360 pixels wide (no page may scroll sideways at any of them):

- The title card keeps a 56px right gutter below 640px — the zoom control's lane. A gutter cannot be late; a measured offset can.
- The summary card's height is measured against the legend with a `ResizeObserver`, not capped at a constant.
- Grid/flex children carrying unbreakable controls need `min-width: 0`, or one `<select>` widens the whole page.
- `calcite-navigation` clips instead of scrolling, so an overflowed header amputates controls without widening the page — the smoke test measures each control's box against the viewport.
- A `calcite-sheet` takes its height from `--calcite-sheet-height`; `--calcite-sheet-max-height` only caps it.
- Controls go above the reservoir list, because the list scrolls inside its own box and anything after it hides behind a nested scroller.

## Environment quirks

- **The ArcGIS map canvas renders blank in headless Chromium** (and generally without a real GPU), even when the layers report ready — so smoke tests assert runtime state via `window.__dashboardReady` rather than trusting screenshots. It renders correctly in a real browser.
- `requestAnimationFrame` never fires in a hidden browser pane, and `view.hitTest()` never settles there — hover cannot be exercised in that environment.
- `node tools/profile-symbols.mjs` measures symbol and filter cost but requires a real, visible browser window, and refuses to run in CI rather than report a perfect score from a renderer that never drew.
