# Using the Dashboard

A reader's guide to the pages and the controls they share. Nothing here requires an account, a sign-in, or an API key.

## The storage map

The [storage map](https://buschbrian.github.io/western-water-dashboard/) is the primary page. Each reservoir is drawn as one composed symbol: a ring sized by how much water the reservoir holds when full, a proportional fill for what is stored now, a dashed accent when the reading is late, and one of five colors for percent full — red for under 20% through blue for 80% and over, in equal 20-point bands chosen to be colorblind-safe.

Point at a reservoir for its name, percent full, current storage, 30-day change, and reading date. Select one — by tapping it, or from the focusable reservoir list — for its complete record: storage, full level and which figure it is, the comparison for this week, history rank, changes over 30 days and one year, reading date, measuring agency, and drainage area. The panel also links to the reservoir's own page.

The storage summary panel carries the analysis controls:

- **Storage level** and **Reporting** filters dim the reservoirs they exclude rather than removing them. The pattern of what remains *is* an answer, and deleting the others would delete it.
- **The place controls run coarsest to finest**: **State**, then **County** once a state is chosen, then **Area size**, then the one hydrologic tier that size names — Region, Subregion or Basin (ADR-095). The three maps ask the place question in that same order. State narrows the roster and changes the totals; County and the hydrologic area are analysis filters that dim what they exclude, narrow the list, table and ranking chart, and leave every total alone. Excluded areas stay in grey for context.
- **Lake Powell** and **Lake Mead** each keep their own switch, because either one is large enough to dominate a regional total — both start *included*, and every page states which way the figure beside it is set (see the [[FAQ]]). The old **Reservoirs** switch between Utah waterbodies and the western roster is gone (ADR-087): scoping always begins with the whole published roster, and Utah is reached through **State** like anywhere else.
- **Compare against** chooses which years "normal" means: the standard 1991–2020 climate period, which the map opens on and which the snowpack page has always used, or the years this site collects (2015 onward). 2015 onward is the driest stretch in the modern record here, so the choice matters — every comparison names its period and how many years stand behind it.
- The **month slider** walks the map back through the months of published history (each reservoir carries twelve of its own). A month a reservoir never reported draws as a small grey circle, not an empty one.

Some reservoirs carry a notice instead of a plain reading. A reservoir held below its full level by a dam safety order, one the operator keeps at a steady level all year, and one that keeps space empty to catch floods each say so in one fixed sentence, because for those the percent full does not mean what it means elsewhere (ADR-114). A reservoir the roster has put on hold shows a short notice where its reading used to be, never a number (ADR-115). The storage summary also states how much storage the daily-reporting reservoirs have gained since each one's own lowest reading in the last 120 days, and says "N of M daily reservoirs" so a reader knows how many could answer (ADR-134).

The **table control** opens a panel under the map listing every reservoir the controls match, sortable by any column, paired with a bar chart that ranks them lowest percent full first. The download button writes exactly the rows and order on screen as a CSV file.

## Shareable links

The address bar always describes the current view. Selection, filters, month, table state, and sort order are written as URL parameters (`?reservoir=`, `?state=`, `?county=`, `?area=`, `?drainage=`, `?level=`, `?class=`, `?late=`, `?month=`, `?table=`, `?sort=`, `?baseline=`), so any filtered, sorted view can be copied and sent — the recipient opens what the sender was looking at. Defaults are written as absence, so an untouched dashboard keeps a clean URL. `?county=` is page-local to the storage map and stays out of the portable set that follows a reader between pages. `?reservoirs=` is no longer read or written at all — an old link carrying it opens the current western view (ADR-087). A first visit with no link and no remembered place offers a short chooser — a state or a river basin and a subject — skippable in one action, never shown over a shared link; the place is remembered between visits and a link always outranks the memory. The storage map loads its map code only after that question closes, so the question appears at once (ADR-120). Every page header can reopen that chooser (ADR-086).

## Storage charts

The [charts workspace](https://buschbrian.github.io/western-water-dashboard/overview.html) opens with **what moved this week**: the storage gained or lost over the last seven days by the reservoirs matching the table's filters, how far their combined level moved, how many rose and fell, and which moved most — by volume, and separately by share of their own size. Its storage figures follow state, county, search, reporting, storage class, the drainage area and the Powell/Mead switches (ADR-149). Its snow and drought figures always describe the whole region, as their headings state. Monthly reservoirs cannot show a weekly storage change; the card also states when snow or drought has no comparison.

Below it, the workspace answers comparison questions a map cannot. Its search, nested place filters, and reporting filter update the KPI strip, all six ArcGIS charts, and the semantic table as one view. Counties group under their state and basins under their subregion in the filter bar; the county list narrows to the chosen state while holding a county across subregion changes, because a county cuts across drainage areas. Each chart names its type, follows the page's light or dark theme, and offers exact values in the table for screen readers and precise reading.

## Reservoir pages

Every published reservoir has [a page of its own](https://buschbrian.github.io/western-water-dashboard/reservoir.html?name=Lake%20Powell) at `reservoir.html?name=...` — the reading and what it is measured against, both comparison periods side by side with their sample sizes, the twelve-month chart and table, where the numbers come from (agency, station identifier, county, drainage area, full-level source), and a CSV download. A unique name works bare; two reservoirs sharing one need the state exactly as the map writes it — "Lost Creek, OR" — and an ambiguous link opens no reservoir rather than picking one. A reservoir whose feed goes quiet keeps its page: it says the reading was withdrawn rather than vanishing into an error.

Lake Powell and Lake Mead lead with surface elevation above the reviewed datum and percent full. The elevation tile states its date when it is late or differs from the storage date. Elevation is a height, never a percent of a datum (ADR-135, ADR-151).

## Snowpack

The [snowpack page](https://buschbrian.github.io/western-water-dashboard/snow.html) shows snow water equivalent — the depth of water the snow would make if it melted — measured daily at about 640 mountain sites across 51 basins in the eleven states the drawn scope reaches. Its place controls follow the same coarsest-to-finest order as the maps — State, Area size, then that tier — without County, because the site payload carries no verified five-digit county identity (ADR-094). The filters that narrow only the site table live in their own **Site options** pane, so a control that changes every figure is never mixed with one that changes a table. It carries the seasonal curve of mean percent of normal for the region or one drainage area, a map filling each drainage area by percent of normal for a chosen day, and per-site and per-basin season cards drawing one water year against its own 1991–2020 median, with published season timing marked. The map opens on the day the region held the most snow in a finished season, because that is the day the rest of the season is judged against. When a new water year starts, the finished season stays readable: it is archived byte for byte on its last morning, the reader can choose between seasons, and the new season is called "most snow so far" rather than a high point until it ends (ADR-121). Where the normal snow is under one inch, an area or site is drawn as "too little normal snow to compare" instead of a misleading percentage. Headline numbers require at least half the sites to report, so early-October flurries cannot become the page's largest number.

## Precipitation

The [precipitation page](https://buschbrian.github.io/western-water-dashboard/precipitation.html) reads rain and snow caught at the same mountain sites. It shows the latest storm's one-, three- and seven-day totals (ADR-129), the total since 1 October against every year since 1991, and a map that fills each drainage area from the stations in it, in the snow map's colours (ADR-125, ADR-131). A **Rain | Soil moisture** switch changes the map to the week's change in soil moisture at the same stations, with frozen readings left out (ADR-142). The page began on the snowpack page and moved to its own address (ADR-130); `snow.html` is the snowpack page again.

The soil-moisture view names its end date and separates its largest increases from its largest decreases (ADR-151).

## River flow

The [river flow page](https://buschbrian.github.io/western-water-dashboard/rivers.html) is in the page menu and navigation bar (ADR-148). An opening table compares the reviewed gauges, followed by cards grouped by their review tier. Every daily mean keeps its review status; gauges are never added together or ranked. A gauge shaped by reservoirs or reduced by diversions is labelled so. A natural gauge is compared with the U.S. Geological Survey's day-of-year percentiles only when that date has more than ten approved years; comparisons with fewer than thirty years say how many they use (ADR-144, ADR-145). The coverage note names the reviewed states: this is a small selection, not a full river network.

## Terminal lakes

The [terminal lakes page](https://buschbrian.github.io/western-water-dashboard/lakes.html) shows natural lakes with no outlet, such as Walker Lake: surface level and volume, with no dam and no full level (ADR-112, ADR-118, ADR-119). They are a separate water type and never count in a reservoir total. The page is reached from the methods and data pages, not the header bar.

## Sharing a figure

A reservoir link shared in a message can show a picture. Two hand-kept share pages exist for Lake Powell and Lake Mead, each with a daily picture captured at deploy time and a committed fallback (ADR-141). The [story view](https://buschbrian.github.io/western-water-dashboard/story.html) is the embedding option: one figure, a theme that never persists, a layout that fits its frame, and nothing computed that the main pages do not already show (ADR-128). [Drought on the Ground](https://buschbrian.github.io/western-water-dashboard/landscape.html) pairs the drought measurements with photographs of the land.

The Powell and Mead pictures include the reading date, datum, observation source and a key for the compared water years. The [reporter guide](https://buschbrian.github.io/western-water-dashboard/reporters.html) explains citation and publishing requests; consult it before reproducing a chart or screenshot.

## Drought

The [drought page](https://buschbrian.github.io/western-water-dashboard/drought.html) reads the U.S. Drought Monitor's weekly national map by drainage area, most severe first, at four area sizes a reader can choose between — regions, subregions, basins, and the finer subbasins this page alone offers, because the coverage method answers at that size and storage and snow do not (ADR-088). Each area shows the share of its land in each drought class in the monitor's own colors — and beside it, the combined reservoir storage that drains that area, because the two can disagree and the disagreement is the story: a full reservoir in a dry basin is a region drawing on saved water. Each area also carries a **drought severity index** — the sum of its cumulative shares, out of 500 — which separates two areas that share a worst class, and can order the list. An area whose measured land falls under 90% of its area is marked as thinly measured wherever it appears and is never quietly dropped from a count (ADR-082). The page states the map's week, release date, and age, marks late data, and offers **change since last week** as its own surface — map, table column, and ranked diverging chart drawn from one computation, showing only the areas that moved and counting the rest.

Three charts read the same week different ways. **How the areas are divided** counts every drainage area once at its own worst class, so the levels nothing is at are visible too. **Dry land against banked water** plots the two shares against each other as a cloud. **The same comparison, in order** ranks the areas worst first, drawing each as two dots on one scale with a line between them: the two shares divide by different things, one by land and one by reservoir capacity, so the site shows both and never states their difference as a number.

The map draws the monitor's polygons over terrain shading, so the pattern sits on ground that shows where the mountains and the desert basins are, and every class keeps exactly the colour the monitor published.

## Accessibility and themes

Every page follows a system, light, or dark theme from the header control, and the maps' backgrounds follow along. Both maps carry a focusable list of every published reservoir in size order, so every site is reachable by keyboard; selections are announced politely, and focus returns where it came from when a popup closes. Visible text is written in Simplified Technical English — "acre-feet", "late data", "highest recorded storage" — and tests enforce it, including sentence length and the words no reader should meet ("RISE", "AWDB", "cadence").

## When something is unavailable

Failure is designed for. If the basemap services cannot be reached, the reservoirs and drainage areas still draw over a plain background with a visible notice. If the reservoir payload cannot be read, the drought figures still render and say the storage comparison is missing. If a map cannot start at all, every number stays available in the charts and tables. A spinner that cannot resolve is treated as a bug, not a loading state.
