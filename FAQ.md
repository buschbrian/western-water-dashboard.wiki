# FAQ

**Why do Lake Powell and Lake Mead each have their own switch?**
Each is large enough to dominate a regional total it enters. Both start *included* in the opening view, and every page states which way the figure beside it is set. The switches are comparisons, not filters — the reservoirs stay in the source data either way.

**Why do filtered-out reservoirs turn grey instead of disappearing?**
Because the pattern is the answer. When you filter to "Under 20%", what remains sits where it sits, and that pattern is exactly what the map is for — deleting the other circles would delete it.

**What does the dashed ring mean? The grey circle?**
A dashed ring means the reading is late: daily sources are late after two days, month-end sources after 45. Late readings stay on the map and in every total, marked. A grey circle means no recent storage reading at all for the shown month.

**What is "percent full" measured against?**
Current storage divided by the reviewed full level, whose source is named per reservoir. Where the operator that publishes the readings also publishes a full level, that figure wins; otherwise the National Inventory of Dams supplies it, chosen as the smallest record figure the water has not been seen above. The U.S. Geological Survey publishes no full level of its own, so every one of its reservoirs divides by the inventory's. Where no figure exists, the highest observed storage since 2015 is the fallback, and every surface says which basis is in use.

**How big is the coverage now?**
Western: hydrologic regions 14 through 18 across eleven states, drawn as 75 basins or 44 subregions or five regions — and, on the drought page only, the finer subbasins ([ADR-088](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-088-offer-huc-8-on-drought-first.md)). The reservoir roster is read from nine providers and snow is measured at about 640 sites. Counts that move with reporting are read from the live payloads; the methods page states today's numbers rather than this page guessing them.

**Why is my state's reservoir count lower than the state's own inventory?**
Because this site tracks reservoirs a public feed reports continuously, with a traceable full level and a confirmed dam — not every impoundment in the state. Each state's gap is reviewed and stated on the methods page: what other source publishes storage there, and roughly how much it would add. Arizona, Nevada, Idaho, Oregon, Washington and Wyoming are the thinnest, and that review names why. Later admissions from the Geological Survey, Salt River Project, Montana, the Army Corps of Engineers and the Central Arizona Project have added to those states since.

**Why do some reservoirs say they are held below their full level, or kept at a steady level?**
For those reservoirs the percent full does not mean what it means elsewhere. A dam safety order, a steady operating level, or space kept empty for floods each change what "full" is, so the page states the reason in one fixed sentence (ADR-114). A reservoir the review has put on hold shows a short notice instead of a number (ADR-115).

**Why is a reservoir's odd-looking reading missing?**
A person has compared the reading with an independent source and found it false. The dashboard excludes such a reading and never repairs it, and an open issue asks the provider to confirm or correct it (ADR-116).

**Why are terminal lakes and river gauges on separate pages?**
A natural lake has no dam and no full level, and a river gauge measures flow, not storage. Putting either in a reservoir total would add unlike things, so each has its own payload and page (ADR-112, ADR-136).

**Is "normal for this week" a long-term climate average?**
It is now, and you can choose. The **Compare against** control offers the standard 1991–2020 climate period, which the site opens on, and the years this site collects (2015 onward). Every comparison names which one it used and how many years stand behind it.

**Why did the numbers drop when the comparison period changed?**
Because the old one flattered them. Until August 2026 the only "normal" was a median over 2015 onward, and nobody chose that period — 2015 is simply where the data pipeline starts asking. Those years are the driest stretch in the modern record here, so every reservoir was being measured against a drought. Both are correct; the standard period is the same one the snowpack page has always used.

**Why do some reservoirs not offer the standard period?**
They are younger than it. A median of three winters is not a climate normal — showing one under that label would be true in every word and wrong as a whole. Those reservoirs fall back to the recent comparison and say so, with their sample size published beside the number. Colorado's newest stations are the clearest case: their gauges were installed in the last few years.

**Does the history rank follow the comparison period?**
No, and that is deliberate. A percentile needs the whole population of earlier values, not one median, and the population this site holds starts in 2015. Making the rank appear to follow the control while it did not would be worse than leaving it where it is, so it stays and the methods page says so.

**A reservoir I linked to vanished — where did it go?**
If its feed stopped reporting for more than sixty days, the roster withdrew it entirely, and the payload states the withdrawal with its name and last reading date. Its own page still loads and says exactly that — a withdrawn reservoir's link explains itself rather than failing to open. If readings resume, it comes back.

**Who builds this — AI or humans?**
Both, with a clean division. All of the UI/UX design, the geographic decisions (what is in scope, how reservoirs are assigned, what each map draws), and the visualization design (colour ramps, class bands, symbols, labels, chart forms) are human-made. Most of the JavaScript/TypeScript and Python implementing those decisions is written with agentic AI, under human review, behind the test suites and decision records. The [[Lessons Learned]] page is the honest account of how that goes.

**Can I use the data in my own project?**
Yes. The JSON the site reads is published at stable paths with full field documentation — see [[Data and Public API]] and the [data page](https://buschbrian.github.io/western-water-dashboard/data.html). It refreshes every morning; source values are provisional and can be revised by their publishers.

**Why did my bookmarked link to the old MapLibre / legacy map still work?**
Retired implementations keep their URLs as small accessible redirects that translate saved parameters to the current storage map. The old engines themselves are gone ([ADR-031](https://github.com/buschbrian/western-water-dashboard/blob/main/docs/decisions/ADR-031-retire-comparison-implementations-and-redirect-their-urls.md)).

**Why doesn't the map ask me to sign in when a basemap fails?**
By policy the map runs anonymously and refuses credential challenges — a public dashboard should never show a password field. Failed basemaps fall through a keyless chain, and if every candidate fails, the reservoirs still draw over a plain background with a notice.

**The map is blank in my automation/screenshot tool — is the site broken?**
The ArcGIS canvas can render blank in headless Chromium, depending on the graphics renderer, even when every layer is ready. Check the page's readiness signal and console errors, then inspect it in a real browser. A screenshot or a ready flag alone cannot establish that every map mark is correct.

**Why does the month slider sometimes show more than twelve months?**
Every reservoir carries twelve months of its own history, but a reservoir with late data carries an *older* twelve — so the months across the whole fleet span further back than any single reservoir's window. The slider covers every month some reservoir reported; the trend chart keeps the newest twelve it can see.
