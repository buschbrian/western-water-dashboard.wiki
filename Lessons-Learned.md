# Lessons Learned

This dashboard is built with agentic AI under close human review, and it says so on its own [methods page](https://buschbrian.github.io/western-water-dashboard/methods.html). This page is the other half of that disclosure: what actually went wrong, which mistakes came back more than once, and what stopped them.

It is written from the repository's own record rather than from recollection — the decision records, the rule list, and the test suites are the evidence.

## The record, in numbers

| | |
|---|---|
| Commits | 415 |
| Architecture decision records | 76, of which **15 are superseded or amended** |
| Rules in [`CLAUDE.md`](https://github.com/buschbrian/western-water-dashboard/blob/main/CLAUDE.md) | 19, plus 14 layout constraints |
| Unit tests | 943, in one Vitest suite |
| Pipeline tests | 546 |
| Browser assertions | 286, plus 14 accessibility runs per suite |

The eleven superseded records and the rule list are the interesting figures. Neither was planned. Each one is a scar: something that went wrong, was understood, and was written down so it could not go wrong the same way again.

## The mistake that kept coming back: fixing the wrong layer

The most expensive pattern, because it looked solved twice.

State boundaries were drawing over the reservoirs — a grey line straight through Flaming Gorge, which sits on the Utah–Wyoming border. An earlier slice moved the hosted boundary layers to the bottom of the operational stack, wrote a comment explaining that borrowed geography belongs behind the subject, and shipped. The line was still there.

The cause is that **a basemap is two layer stacks, not one**. `baseLayers` draw below everything; `referenceLayers` draw *above every operational layer*, so place names stay readable over whatever a map puts on the ground. The Oceans style carries `World Ocean Reference` in that second stack, and it contains administrative boundaries as well as labels. The line was never in the stack being reordered, and no amount of operational ordering could have moved it. This is now [ADR-042](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-042-sink-the-basemaps-reference-layers-below-the-data.md).

What ended the loop was not better reasoning. It was opening the live map and printing `basemap.referenceLayers`. One measurement retired a fix that had already survived review and a release.

The same shape appeared twice more in the same week:

- The reservoir details panel overlapped, and the obvious suspect was the values being too long. Measured live, the two-column grid resolved to **261px and 14px** — the *label* column was taking everything and the values were wrapping inside fourteen pixels.
- The storage histogram was "hard to read". It had four unexplained overlay lines because the chart's legend was switched off and no key had ever been drawn beside it.

In each case the guess was plausible and wrong, and a measurement took under a minute.

## The environment reports success while failing

A whole family of these, and the reason the project publishes readiness signals at all:

- **The ArcGIS canvas renders blank in headless Chromium.** Screenshots from CI prove far less than they appear to, so `window.__dashboardReady` became the source of truth, with one fact per field.
- **A mistyped label font does not fail — it 404s and falls back silently.** The SDK builds its glyph-atlas slug from the family *and* the weight, so asking for `"Atkinson Hyperlegible Next Regular"` requested `atkinson-hyperlegible-next-regular-regular`. The page looked fine. Only a font-host watcher in the browser suite caught it.
- **A content policy broke the charts with no console violation**, because the SDK's workers `importScripts` from the CDN and simply hung.
- **`ResizeObserver` never fires where nothing is compositing.** Its callbacks are delivered with the rendering steps, so in a hidden pane or headless CI they never arrive — while `getBoundingClientRect` reports the new size perfectly well.
- **Turning on one component feature 404s an icon.** Enabling the shell panel's `resizable` pulled in a Calcite icon that was not in the committed asset set: a console error at every width, not a visibly missing glyph.
- **A hover that reads a field no feature carries never errors — it just never resolves.** When the drainage areas moved to the hosted service, their features stopped carrying `area_name` and answered with `name` instead; the storage map's drainage hover card went silently dark while the reservoir hover beside it kept passing. Nothing threw, nothing logged, and the suite only drove that hover on two of the three maps. Found by a multi-agent review of the branch, confirmed by finally driving the third map's hover — which is now in the suite.

Every one of these is invisible to reasoning and obvious to measurement. The part that agentic development genuinely helps with is that an agent can afford to measure *every time* — start a server, query the DOM, count the requests, read the layer list — where a person would reasonably trust the code and move on.

## Numbers that do not mean what their name suggests

The domain's own contribution, and the hardest class to catch because nothing ever errors:

- **`change_7d_pct` is a share of the previous reading**, not points of capacity. A small reservoir going from 505 to 1,069 acre-feet reports +111.9%, which is true and is a doubling; Lake Powell losing 69,480 acre-feet in the same week is the actual regional story. Naming either one "the biggest move" without saying by what measure was the easiest lie the site could have told.
- **`first_obs` read `2015-01-01` for all sixty-nine reservoirs**, which was never a fact about the providers — it was the pipeline's own start date. The real records reach 1963 for Lake Powell, 1911 for Bear Lake, 1932 for Utah Lake. Every "normal for this week" on the site was therefore an accidental drought-decade baseline, and correcting it moved Lake Powell from 44.6% of normal to 35.0%. That is [ADR-041](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-041-let-the-reader-choose-the-comparison-period.md).
- **A three-year median labelled "1991 through 2020"** for a dam built in 2017 — true in every word and wrong as a whole.
- **Storage and snow shared byte-identical colours** across two pages, so two unrelated quantities were speaking one colour language. Now [ADR-032](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-032-one-colour-language-per-map-across-pages.md), enforced by a test.
- **Two shares with different denominators were nearly subtracted into one figure.** A share of land minus a share of reservoir capacity is not a quantity of anything, and a bar drawn from a zero baseline would have asserted that it is. [ADR-046](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-046-never-subtract-shares-with-different-denominators.md).

## Tests whose premise had expired

Three times a test failed and the *test* was the thing that was wrong:

- The map extent test pinned the zoom envelope to the frozen module under the title "the region both production maps already use" — but [ADR-031](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-031-retire-comparison-implementations-and-redirect-their-urls.md) had retired the second map long before. The parity was real when written and had quietly become a constraint on a value that needed correcting. [ADR-044](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-044-the-view-envelope-is-the-views-own.md) narrows it.
- A deployment test asserted page titles that a rename had superseded.
- A details-panel test failed because `innerText` returns what CSS *transformed*, not what the code wrote — which turned out to be reporting something real, since long uppercase labels are genuinely harder to read.

The discipline that helps: when a test fails, decide whether the assertion died or the premise did. Deliberately narrowing a test is sometimes correct, and saying so out loud is what keeps it honest.

## The agent's own repeats

The least flattering category, and the one most worth recording. Within a single working session:

- **PowerShell here-string syntax used in a Bash tool** that documents not to.
- **A heredoc silently mangling backslashes, twice** — once corrupting a workflow file into a literal `\n`, once making a patch fail with no visible cause. Only fixed by giving up on backslashes and editing by line index.
- **A backtick inside a comment in a TypeScript template literal**, which closed the string and broke the file.
- **A line-range replacement that swallowed neighbouring code** and left a duplicate function behind.
- **A test fixture that never spread its overrides**, producing eight failures that were entirely the fixture's fault.

The pattern is consistent: reaching for a clever text transformation instead of the boring tool. The fix each time was to stop being clever.

## What actually solved these

Not reasoning — **converting each scar into something executable**.

An agent starting a new session has no memory of the Flaming Gorge line, the font slug, or the fourteen-pixel column. The rule list, the decision records and the test suites are what survive between sessions, and they are why the same mistake gets progressively harder to make. The browser suite caught the Calcite icon 404 before anyone saw it. It would have caught the boundary line too, had there been a measurement to write the check from — which is why `basemapReferenceSunk` is now a readiness field.

Where the approach clearly outperforms is **measuring before deciding**. The map card's aspect ratio going from 2.70 to 1.87, the 1.2:1 contrast of a near-black dot on the drought monitor's darkest class, the 0.029-point accuracy of the area arithmetic, the 66,003 against 133,753 acre-foot difference Lake Powell makes to a weekly total — none of those were judgment calls once measured, and every one of them would have been an argument otherwise.

Where it repeatedly underperforms is **believing a fix worked because the reasoning was sound**. Every example in the first section.

## Still unresolved

Two things, stated plainly.

**Some decisions never converged.** Map symbol sizing and label placement took four records — [ADR-022](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-022-scale-the-reservoir-symbols-with-the-view.md) superseded by 025, superseded by 027, superseded by [ADR-030](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-030-draw-drainage-area-names-below-reservoirs.md). That is a question that kept being re-answered rather than a mistake that was fixed, and the honest reading is that cartographic judgement resisted being settled from measurements alone.

**Nothing visual can be verified without a person.** The map canvas does not render in the environments available to automation, so terrain shading, colour balance and visual hierarchy all reach production on a human's eye. That is a real ceiling on the method, and it is why the last word on this project is always the reviewer's.
