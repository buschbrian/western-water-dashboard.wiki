# Architecture Decision Records

Why the project is built the way it is. Code shows what was built; the [records](https://github.com/buschbrian/western-water-dashboard/tree/main/docs/decisions) explain why, and what was rejected on the way.

Each record is written when the decision is made and **not edited afterwards** except to change its status. When a decision changes, a new record supersedes the old one — the history is the point. Where an ADR and the [modernization journal](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/history/modernization-2026.md) overlap, the plan is the narrative and the record is the decision.

## Index

Links go to the records in the repository. Superseded records remain part of the history — read them with their successor. The maintained index lives beside them at [`docs/decisions/README.md`](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/README.md), grouped by question.

| | Decision | Status |
|---|---|---|
| [ADR-001](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-001-adopt-a-build-step.md) | Adopt a build step, retiring the zero-build constraint | Accepted |
| [ADR-002](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-002-data-is-copied-never-bundled.md) | Runtime data is copied into the published output, never bundled | Accepted |
| [ADR-003](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-003-capacity-from-the-national-inventory-of-dams.md) | Take reservoir capacity from the National Inventory of Dams | Accepted; ADR-070 prefers the operator's own figure where there is one |
| [ADR-004](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-004-no-api-key-and-refuse-credential-challenges.md) | Run the ArcGIS map without an API key, and refuse credential challenges | Accepted |
| [ADR-005](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-005-commit-generalized-watershed-boundaries.md) | Commit one generalized watershed boundary file | Superseded by ADR-037 |
| [ADR-006](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-006-simplified-technical-english.md) | Write all visible text in Simplified Technical English | Accepted |
| [ADR-007](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-007-two-rendering-engines.md) | Keep two rendering engines, and keep the old pages live | Superseded by ADR-016 |
| [ADR-008](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-008-one-class-break-table.md) | One class-break table is the single source of truth for colour | Accepted |
| [ADR-009](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-009-geography-is-drainage-areas-that-touch-utah.md) | The dashboard's geography is drainage areas that intersect Utah | Superseded by ADR-010 |
| [ADR-010](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-010-colorado-and-great-basin-systems-only.md) | Narrow the geography to the Colorado and Great Basin systems | Accepted |
| [ADR-011](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-011-separate-location-scope-from-lake-powell.md) | Separate reservoir location from Lake Powell inclusion | Superseded by ADR-013 |
| [ADR-012](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-012-build-phase-2-beside-production.md) | Build the Phase 2 shell beside the production pages | Superseded by ADR-019 |
| [ADR-013](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-013-count-reservoirs-whose-waterbody-intersects-utah.md) | Count reservoirs whose waterbody intersects Utah | Accepted |
| [ADR-014](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-014-use-the-ugrc-utah-state-boundary.md) | Use the maintained UGRC Utah state boundary | Superseded by ADR-067 |
| [ADR-015](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-015-confirm-a-dam-by-position-before-name.md) | Confirm a reservoir's dam by position before name | Accepted |
| [ADR-016](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-016-arcgis-is-the-primary-application.md) | Make ArcGIS the primary application and keep legacy pages for comparison | Superseded by ADR-019 |
| [ADR-017](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-017-map-geography-comes-from-the-drainage-areas.md) | The map's geography is derived from the drainage areas | Accepted |
| [ADR-018](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-018-reference-data-ships-as-one-versioned-export.md) | Capacity and geography ship as one versioned reference export | Accepted |
| [ADR-019](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-019-cut-over-the-root-and-chain-refresh-deploys.md) | Put ArcGIS 5.1 at the root and deploy successful refreshes | Superseded by ADR-031 |
| [ADR-020](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-020-every-published-reservoir-is-reachable.md) | Every published reservoir is reachable from the map | Accepted |
| [ADR-021](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-021-snow-telemetry-goes-on-a-view-of-its-own.md) | Snow telemetry goes on a view of its own | Accepted |
| [ADR-022](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-022-scale-the-reservoir-symbols-with-the-view.md) | Scale the reservoir symbols with the view | Superseded by ADR-025 |
| [ADR-023](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-023-fill-the-empty-drainage-areas.md) | Add reviewed sites to the empty drainage areas | Accepted |
| [ADR-024](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-024-use-full-resolution-watersheds-for-snow-sites.md) | Use full-resolution watersheds for snow sites | Accepted |
| [ADR-025](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-025-keep-map-symbols-fixed-and-label-each-drainage-area-once.md) | Keep map symbols fixed and label each drainage area once | Superseded by ADR-027 |
| [ADR-026](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-026-quote-machine-identifiers-in-api-documentation.md) | Quote machine identifiers in API documentation | Accepted |
| [ADR-027](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-027-use-css-pixels-for-map-symbols-and-opening-labels.md) | Use CSS pixels for map symbols and opening labels | Superseded by ADR-030 |
| [ADR-028](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-028-use-equal-bands-and-a-colorblind-safe-ramp.md) | Use equal storage bands and a colorblind-safe ramp | Accepted |
| [ADR-029](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-029-the-table-narrows-where-the-map-dims.md) | The table narrows where the map dims | Accepted |
| [ADR-030](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-030-draw-drainage-area-names-below-reservoirs.md) | Draw drainage-area names below reservoir symbols | Superseded by ADR-047 |
| [ADR-031](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-031-retire-comparison-implementations-and-redirect-their-urls.md) | Retire comparison implementations and redirect their URLs | Accepted |
| [ADR-032](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-032-one-colour-language-per-map-across-pages.md) | One colour language per map, enforced across pages | Accepted |
| [ADR-033](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-033-open-every-map-on-the-oceans-basemap.md) | Open every map on the Oceans basemap | Accepted |
| [ADR-034](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-034-hosted-boundary-layers-with-a-deadline.md) | Take state and county boundaries from hosted services, against a deadline | Accepted |
| [ADR-035](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-035-a-label-ladder-tied-to-containment.md) | A label ladder tied to containment, shared with the symbols | Accepted |
| [ADR-036](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-036-accessibility-is-a-gate-and-a-measured-content-policy.md) | Make accessibility a gate, and write the content policy from measurement | Accepted |
| [ADR-037](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-037-refetch-the-boundaries-at-the-resolution-the-source-stops-adding.md) | Refetch the drainage boundaries at the resolution the source stops adding detail | Accepted |
| [ADR-038](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-038-split-the-snow-classes-and-move-to-a-scientific-colour-map.md) | Split the bottom snow class, and take the ramp from a scientific colour map | Accepted |
| [ADR-039](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-039-draw-percent-full-with-a-sequential-ramp.md) | Draw percent full with a sequential ramp, and free the ring from it | Accepted |
| [ADR-040](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-040-open-the-snow-map-on-the-season-peak.md) | Open the snow map on the season's peak snow | Accepted |
| [ADR-041](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-041-let-the-reader-choose-the-comparison-period.md) | Let the reader choose the comparison period, and open on the standard one | Accepted |
| [ADR-042](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-042-sink-the-basemaps-reference-layers-below-the-data.md) | Sink the basemap's reference layers below this project's data | Accepted |
| [ADR-043](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-043-shade-thematic-fills-from-above-with-a-no-key-hillshade.md) | Shade thematic fills from above, with a hillshade that needs no key | Superseded by ADR-054 |
| [ADR-044](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-044-the-view-envelope-is-the-views-own.md) | The zoom envelope belongs to the view, not to the frozen module | Accepted |
| [ADR-045](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-045-name-the-site-for-the-water-and-each-page-for-its-subject.md) | Name the site for the water, and each page for its own subject | Accepted |
| [ADR-046](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-046-never-subtract-shares-with-different-denominators.md) | Never subtract two shares with different denominators | Accepted |
| [ADR-047](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-047-let-the-label-engine-place-drainage-names.md) | Let the label engine place the drainage-area names | Accepted |
| [ADR-048](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-048-publish-the-roster-not-the-polygons.md) | Publish the drainage roster, not the drainage polygons | Accepted |
| [ADR-049](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-049-stop-publishing-the-drainage-polygons.md) | Stop publishing the drainage polygons | Accepted |
| [ADR-050](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-050-the-drawn-level-is-the-scopes-not-the-views.md) | The drawn level is the scope's, not the view's | Accepted |
| [ADR-051](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-051-revalidate-do-not-refetch.md) | Revalidate, do not refetch | Accepted |
| [ADR-052](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-052-write-the-snow-calendar-once.md) | Write the snow calendar once | Accepted |
| [ADR-053](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-053-scope-the-west-by-drainage-not-longitude.md) | Scope the west by where the water goes, not by longitude | Accepted |
| [ADR-054](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-054-make-the-terrain-the-ground-under-the-drought-classes.md) | Make the terrain the ground under the drought classes | Superseded by ADR-061 |
| [ADR-055](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-055-measure-area-geodesically-and-keep-the-sampler-spherical.md) | Measure area geodesically, and keep the sampler spherical | Accepted |
| [ADR-056](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-056-withdraw-a-reading-that-belongs-to-another-season.md) | Withdraw a reading that belongs to another season | Accepted |
| [ADR-057](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-057-a-dam-identifier-names-a-project-not-a-structure.md) | A dam identifier names a project, not a structure | Accepted |
| [ADR-058](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-058-assign-the-county-from-the-water-not-the-dam.md) | Assign the county from the water, not the dam | Accepted |
| [ADR-059](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-059-not-measured-is-not-no-drought.md) | Not measured is not no drought | Accepted |
| [ADR-060](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-060-three-questions-about-a-state.md) | Three questions about a state | Accepted |
| [ADR-061](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-061-reference-geometry-over-continuous-data-only.md) | Reference geometry may sit over continuous data, never over discrete | Accepted |
| [ADR-062](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-062-admit-lake-mead-and-generalize-the-dominant-reservoir-control.md) | Admit Lake Mead, and generalize the dominant-reservoir control | Accepted |
| [ADR-063](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-063-draw-the-west-and-open-on-the-roster.md) | Draw the whole west, and open on the areas that hold reservoirs | Accepted; roster/opening coupling narrowed by ADR-068 |
| [ADR-064](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-064-offer-two-levels-and-let-the-reader-choose.md) | Offer two hydrologic levels, and let the reader choose | Accepted |
| [ADR-065](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-065-the-ceiling-is-the-largest-figure-the-record-holds.md) | The ceiling is the largest figure the record holds, plus a surcharge | Accepted |
| [ADR-066](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-066-a-reservoir-is-keyed-by-its-station-not-its-name.md) | A reservoir is keyed by its station, not by its name | Accepted |
| [ADR-067](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-067-retire-the-state-mask.md) | Retire the state mask, and stop publishing the state boundary | Accepted |
| [ADR-068](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-068-move-the-roster-scope-west-and-decouple-the-opening-box.md) | Move the roster scope west, and decouple the opening box from it | Accepted |
| [ADR-069](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-069-deduplicate-reservoirs-by-dam-identity.md) | Deduplicate reservoirs by dam identity | Accepted |
| [ADR-070](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-070-the-operators-own-full-level-is-the-denominator.md) | Where the operator publishes a full level, that is the denominator | Accepted; narrows ADR-003's implementation, not its reasoning |
| [ADR-071](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-071-one-drainage-area-control-to-a-page.md) | One drainage-area control to a page | Accepted |
| [ADR-072](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-072-divide-by-a-figure-the-water-has-not-been-seen-above.md) | Divide by a figure the water has not been seen above | Accepted; narrows ADR-003's implementation, not its reasoning |
| [ADR-073](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-073-draw-the-regions-too-and-read-them-from-their-own-publisher.md) | Draw the regions too, and read them from their own publisher | Accepted; extends ADR-064 to a third level |
| [ADR-074](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-074-compare-the-week-with-the-one-before-it.md) | Compare the week with the one before it | Accepted; narrows ADR-063's one-archive decision |
| [ADR-075](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-075-draw-the-spread-chart-rather-than-configure-it.md) | Draw the spread chart rather than configure it | Accepted |
| [ADR-076](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-076-nest-the-place-menus-and-let-the-heading-carry-the-state.md) | Nest the place menus and let the heading carry the state | Accepted; amends ADR-058's reader-facing-label clause |

## Adding a new record

Write it when the decision is made, in the same numbered format, and never edit an accepted record afterwards except to mark it superseded. If later work contradicts an accepted ADR, that is the signal to write a new one — not to quietly change the old one.
