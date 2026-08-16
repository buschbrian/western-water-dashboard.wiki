# FAQ

**Why is Lake Powell excluded by default?**
Its volume dwarfs everything else — with Powell included, every statewide percentage becomes a statement about one reservoir. It starts excluded from the default map, metrics, charts, and table (by its stable Bureau of Reclamation identifier), remains in the source data, and can be included with the scope control.

**Why do filtered-out reservoirs turn grey instead of disappearing?**
Because the pattern is the answer. When you filter to "Under 20%", the fact that the empty reservoirs are the southern half of the state is exactly what the map is for — deleting the other circles would delete the context that shows it.

**What does the dashed ring mean? The grey circle?**
A dashed ring means the reading is late: daily sources are late after two days, month-end sources after 45. Late readings stay on the map and in every total, marked. A grey circle means no recent storage reading at all for the shown month.

**What is "percent full" measured against?**
Current storage divided by capacity. Capacity comes from the National Inventory of Dams for Reclamation sites (each tied to a position-confirmed dam) and provider metadata for others. Where no capacity exists, the highest observed storage since 2015 is the fallback, and the details panel says which basis is in use.

**Why fourteen drainage areas, and why is Upper Snake missing?**
A drainage area is in scope when it touches Utah *and* belongs to the Colorado River or Great Basin systems. Upper Snake clips Utah's northern edge but drains to the Columbia, and its storage stations are Idaho reservoirs — so it is out, and no published number ever included it.

**Why are out-of-state reservoirs like Flaming Gorge and Fontenelle on a Utah dashboard?**
Water does not stop at the state line. Reservoirs are assigned by where their dam drains, and basins that drain through Utah are part of Utah's water story — every published drainage area has tracked storage, including reviewed Colorado and Wyoming sites.

**Is "normal for this week" a long-term climate average?**
No — it is the median of observations near the same calendar date from 2015 onward, which is a predominantly dry record. The methods page carries this warning; treat the comparison as "versus recent years", not "versus history".

**Can I use the data in my own project?**
Yes. The JSON the site reads is published at stable paths with full field documentation — see [[Data and Public API]] and the [data page](https://buschbrian.github.io/utah-reservoir-dashboard/data.html). It refreshes every morning; source values are provisional and can be revised by their publishers.

**Why did my bookmarked link to the old MapLibre / legacy map still work?**
Retired implementations keep their URLs as small accessible redirects that translate saved parameters to the current storage map. The old engines themselves are gone ([ADR-031](https://github.com/buschbrian/utah-reservoir-dashboard/blob/main/docs/decisions/ADR-031-retire-comparison-implementations-and-redirect-their-urls.md)).

**Why doesn't the map ask me to sign in when a basemap fails?**
By policy the map runs anonymously and refuses credential challenges — a public dashboard should never show a password field. Failed basemaps fall through a keyless chain, and if every candidate fails, the reservoirs still draw over a plain background with a notice.

**The map is blank in my automation/screenshot tool — is the site broken?**
No. The ArcGIS canvas renders blank in headless Chromium (and generally without a real GPU) even when every layer is ready. Real browsers render it fine; automated checks should read the `window.__dashboardReady` signal instead of trusting pixels.

**Why does the month slider sometimes show more than twelve months?**
Every reservoir carries twelve months of its own history, but a reservoir with late data carries an *older* twelve — so the months across the whole fleet span further back than any single reservoir's window. The slider covers every month some reservoir reported; the trend chart keeps the newest twelve it can see.
