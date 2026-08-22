# Using the Dashboard

A reader's guide to the five views and the controls they share. Nothing here requires an account, a sign-in, or an API key.

## The storage map

The [storage map](https://buschbrian.github.io/western-water-dashboard/) is the primary page. Each reservoir is drawn as one composed symbol: a ring sized by how much water the reservoir holds when full, a proportional fill for what is stored now, a dashed accent when the reading is late, and one of five colors for percent full — red for under 20% through blue for 80% and over, in equal 20-point bands chosen to be colorblind-safe.

Point at a reservoir for its name, percent full, current storage, 30-day change, and reading date. Select one — by tapping it, or from the focusable reservoir list — for its complete record: storage, full level and which figure it is, the comparison for this week, history rank, changes over 30 days and one year, reading date, measuring agency, and drainage area. The panel also links to the reservoir's own page.

The storage summary panel carries the analysis controls:

- **Storage level** and **Reporting** filters dim the reservoirs they exclude rather than removing them. The pattern of what remains *is* an answer, and deleting the others would delete it.
- **The place menus show their hierarchy**: basins sit under their subregion and subregions under their region as indented groups inside one menu, and counties group under their state. Excluded areas dim and stay in grey for context; every total keeps counting all of them.
- **Reservoirs** switches between Utah waterbodies and every published western reservoir. **Lake Powell** and **Lake Mead** each keep their own switch, because either one is large enough to dominate a regional total — both start *included*, and every page states which way the figure beside it is set (see the [[FAQ]]).
- **Compare against** chooses which years "normal" means: the standard 1991–2020 climate period, which the map opens on and which the snowpack page has always used, or the years this site collects (2015 onward). 2015 onward is the driest stretch in the modern record here, so the choice matters — every comparison names its period and how many years stand behind it.
- The **month slider** walks the map back through the months of published history (each reservoir carries twelve of its own). A month a reservoir never reported draws as a small grey circle, not an empty one.

The **table control** opens a panel under the map listing every reservoir the controls match, sortable by any column, paired with a bar chart that ranks them lowest percent full first. The download button writes exactly the rows and order on screen as a CSV file.

## Shareable links

The address bar always describes the current view. Selection, filters, month, table state, and sort order are written as URL parameters (`?reservoir=`, `?state=`, `?area=`, `?drainage=`, `?class=`, `?late=`, `?month=`, `?table=`, `?sort=`, `?baseline=`), so any filtered, sorted view can be copied and sent — the recipient opens what the sender was looking at. Defaults are written as absence, so an untouched dashboard keeps a clean URL. A first visit with no link and no remembered place offers a short chooser — a state or a river basin and a subject — skippable in one action, never shown over a shared link; the place is remembered between visits and a link always outranks the memory.

## Storage charts

The [charts workspace](https://buschbrian.github.io/western-water-dashboard/overview.html) opens with **what moved this week**: how much water the region gained or lost over the last seven days, how far the combined level moved, how many reservoirs rose and fell, and which moved most — by volume, and separately by share of their own size, because those are usually different reservoirs. It says what it could not measure too: the reservoirs that report monthly cannot show a weekly change, snow has no comparison once the sites melt out, and only recent weeks of drought coverage carry their predecessor.

Below it, the workspace answers comparison questions a map cannot. Its search, nested place filters, and reporting filter update the KPI strip, all six ArcGIS charts, and the semantic table as one view. Counties group under their state and basins under their subregion in the filter bar; the county list narrows to the chosen state while holding a county across subregion changes, because a county cuts across drainage areas. Each chart names its type, follows the page's light or dark theme, and offers exact values in the table for screen readers and precise reading.

## Reservoir pages

Every published reservoir has [a page of its own](https://buschbrian.github.io/western-water-dashboard/reservoir.html?name=Lake%20Powell) at `reservoir.html?name=...` — the reading and what it is measured against, both comparison periods side by side with their sample sizes, the twelve-month chart and table, where the numbers come from (agency, station identifier, county, drainage area, full-level source), and a CSV download. A unique name works bare; two reservoirs sharing one need the state exactly as the map writes it — "Lost Creek, OR" — and an ambiguous link opens no reservoir rather than picking one. A reservoir whose feed goes quiet keeps its page: it says the reading was withdrawn rather than vanishing into an error.

## Snowpack

The [snowpack page](https://buschbrian.github.io/western-water-dashboard/snow.html) shows snow water equivalent — the depth of water the snow would make if it melted — measured daily at 637 mountain sites across 51 basins in the eleven states the drawn scope reaches. It carries the seasonal curve of mean percent of normal for the region or one drainage area, a map filling each drainage area by percent of normal for a chosen day, and per-site and per-basin season cards drawing one water year against its own 1991–2020 median, with published season timing marked. The map opens on the day the region held the most snow, because that is the day the rest of the season is judged against. Headline numbers require at least half the sites to report, so early-October flurries cannot become the page's largest number.

## Drought

The [drought page](https://buschbrian.github.io/western-water-dashboard/drought.html) reads the U.S. Drought Monitor's weekly national map by drainage area, most severe first, at three area sizes a reader can choose between. Each area shows the share of its land in each drought class in the monitor's own colors — and beside it, the combined reservoir storage that drains that area, because the two can disagree and the disagreement is the story: a full reservoir in a dry basin is a region drawing on saved water. The page states the map's week, release date, and age, marks late data, and offers **change since last week** as its own surface — map, table column, and ranked diverging chart drawn from one computation, showing only the areas that moved and counting the rest.

Three charts read the same week different ways. **How the areas are divided** counts every drainage area once at its own worst class, so the levels nothing is at are visible too. **Dry land against banked water** plots the two shares against each other as a cloud. **The same comparison, in order** ranks the areas worst first, drawing each as two dots on one scale with a line between them: the two shares divide by different things, one by land and one by reservoir capacity, so the site shows both and never states their difference as a number.

The map draws the monitor's polygons over terrain shading, so the pattern sits on ground that shows where the mountains and the desert basins are, and every class keeps exactly the colour the monitor published.

## Accessibility and themes

Every page follows a system, light, or dark theme from the header control, and the maps' backgrounds follow along. Both maps carry a focusable list of every published reservoir in size order, so every site is reachable by keyboard; selections are announced politely, and focus returns where it came from when a popup closes. Visible text is written in Simplified Technical English — "acre-feet", "late data", "highest recorded storage" — and tests enforce it, including sentence length and the words no reader should meet ("RISE", "AWDB", "cadence").

## When something is unavailable

Failure is designed for. If the basemap services cannot be reached, the reservoirs and drainage areas still draw over a plain background with a visible notice. If the reservoir payload cannot be read, the drought figures still render and say the storage comparison is missing. If a map cannot start at all, every number stays available in the charts and tables. A spinner that cannot resolve is treated as a bug, not a loading state.
