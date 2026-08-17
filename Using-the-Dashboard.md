# Using the Dashboard

A reader's guide to the four views and the controls they share. Nothing here requires an account, a sign-in, or an API key.

## The storage map

The [storage map](https://buschbrian.github.io/utah-reservoir-dashboard/) is the primary page. Each reservoir is drawn as one composed symbol: a ring sized by how much water the reservoir holds when full, a proportional fill for what is stored now, a dashed accent when the reading is late, and one of five colors for percent full — red for under 20% through blue for 80% and over, in equal 20-point bands chosen to be colorblind-safe.

Point at a reservoir for its name, percent full, current storage, 30-day change, and reading date. Select one — by tapping it, or from the focusable reservoir list — for its complete record: storage, capacity, the normal for this week, history rank, changes over 30 days and one year, reading date, measuring agency, and drainage area.

The storage summary panel carries the analysis controls:

- **Storage level** and **Reporting** filters dim the reservoirs they exclude rather than removing them. The empty reservoirs being the southern half of the state *is* an answer, and deleting the others would delete it.
- **Drainage area** filters the same way: the chosen basin stays bright, the rest stay in grey for context, and every total keeps counting all of them.
- **Reservoirs** switches between Utah waterbodies and the connected out-of-state scope, and controls whether Lake Powell is included (it starts excluded — see the [[FAQ]]).
- **Compare against** chooses which years "normal" means: the standard 1991–2020 climate period, which the map opens on and which the snowpack page has always used, or the years this site collects (2015 onward). The choice matters more than it sounds — Lake Powell reads 44.6% of normal against the recent period and 35.0% against the standard one, because 2015 onward is the driest stretch in the modern record here. Sixty-three of the sixty-nine reservoirs have enough years for the standard period; the rest are newer than it and each says so rather than showing a median drawn from three winters.
- The **month slider** walks the map back through the months of published history (each reservoir carries twelve of its own). A month a reservoir never reported draws as a small grey circle, not an empty one.

The **table control** opens a panel under the map listing every reservoir the controls match, sortable by any column, paired with a bar chart that ranks them lowest percent full first. The download button writes exactly the rows and order on screen as a CSV file.

## Shareable links

The address bar always describes the current view. Selection, filters, month, table state, and sort order are written as URL parameters (`?reservoir=`, `?drainage=`, `?class=`, `?late=`, `?month=`, `?table=`, `?sort=`, `?baseline=`), so any filtered, sorted view can be copied and sent — the recipient opens what the sender was looking at. Defaults are written as absence, so an untouched dashboard keeps a clean URL. Older parameter names from earlier releases still open correctly.

## Storage charts

The [charts workspace](https://buschbrian.github.io/utah-reservoir-dashboard/overview.html) opens with **what moved this week**: how much water the region gained or lost over the last seven days, how far the combined level moved, how many reservoirs rose and fell, and which moved most — by volume, and separately by share of their own size, because those are usually different reservoirs. It says what it could not measure too: the reservoirs that report monthly cannot show a weekly change, snow has no comparison once the sites melt out, and only one week of drought coverage is kept. The storage figures follow the scope controls, so turning Lake Powell off changes them; the snow and drought figures describe the whole region and cannot follow a reservoir scope.

Below it, the workspace answers comparison questions a map cannot. Its search, drainage-area, and reporting filters update the KPI strip, all six ArcGIS charts, and the semantic table as one view. Each chart names its type, follows the page's light or dark theme, and offers exact values in the table for screen readers and precise reading.

## Snowpack

The [snowpack page](https://buschbrian.github.io/utah-reservoir-dashboard/snow.html) shows snow water equivalent — the depth of water the snow would make if it melted — measured daily at 217 mountain sites. It carries the seasonal curve of mean percent of normal for the region or one drainage area, a map filling each drainage area by percent of normal for a chosen day, and a per-site card drawing one site's water year against its own 1991–2020 median, with its published season timing marked. The map opens on the day the region held the most snow, because that is the day the rest of the season is judged against, and it carries its colour key on the map itself. Headline numbers require at least half the sites to report, so early-October flurries cannot become the page's largest number.

## Drought

The [drought page](https://buschbrian.github.io/utah-reservoir-dashboard/drought.html) reads the U.S. Drought Monitor's weekly national map by drainage area, most severe first. Each area shows the share of its land in each drought class in the monitor's own colors — and beside it, the combined reservoir storage that drains that area, because the two can disagree and the disagreement is the story: a full reservoir in a dry basin is a region drawing on saved water. The page states the map's week, release date, and age, and marks the data late if a weekly release is missed.

Three charts read the same week different ways. **How the areas are divided** counts every drainage area once at its own worst class, so the levels nothing is at are visible too — in the week of 11 August 2026 that was the finding, with no area at all clear, abnormally dry, or in moderate drought. **Dry land against banked water** plots the two shares against each other as a cloud. **The same comparison, in order** ranks the areas worst first, drawing each as two dots on one scale with a line between them: the two shares divide by different things, one by land and one by reservoir capacity, so the site shows both and never states their difference as a number.

The map draws the monitor's polygons over terrain shading, so the pattern sits on ground that shows where the mountains and the desert basins are, and every class keeps exactly the colour the monitor published.

## Accessibility and themes

Every page follows a system, light, or dark theme from the header control, and the maps' backgrounds follow along. Both maps carry a focusable list of every published reservoir in size order, so every site is reachable by keyboard; selections are announced politely, and focus returns where it came from when a popup closes. Visible text is written in Simplified Technical English — "acre-feet", "late data", "highest recorded storage" — and tests enforce it.

## When something is unavailable

Failure is designed for. If the basemap services cannot be reached, the reservoirs and drainage areas still draw over a plain background with a visible notice. If the reservoir payload cannot be read, the drought figures still render and say the storage comparison is missing. If a map cannot start at all, every number stays available in the charts and tables. A spinner that cannot resolve is treated as a bug, not a loading state.
