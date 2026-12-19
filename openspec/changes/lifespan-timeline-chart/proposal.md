# Proposal

## Why

Gramps Web's existing tree views (Ancestor, Descendant, Hourglass, Relationship, Fan) show *relationships* but not *time*: there is no view that lets a user see at a glance which ancestors' lives overlapped, how old a parent was at a child's birth, or how generations relate to historical context. [Feature request #1381](https://github.com/gramps-project/gramps-web/issues/1381) asked for exactly this. This change adds a new "Lifespans" tab that plots each ancestor as a lifespan bar on one shared calendar.

## What Changes

- Add a new "Lifespans" tab to the Family Tree view, alongside the existing Ancestor/Descendant/Hourglass/Relationship/Fan tabs.
- Render each ancestor (up to the configured "Max Ancestor Generations") as a horizontal lifespan bar on a shared, zoomable/pannable time axis.
- Cluster bars by generation (Central Person / Parents / Grandparents / Great-grandparents / ...) with a labeled, dashed divider between clusters, oldest generation at the top.
- Color-code each bar's sex indicator using the app's existing sex-color convention; bar fill uses the same neutral "bubble" background as the other tree charts.
- Draw dashed parent→child connector lines at each child's birth date, anchored to the correct parent/child bar borders (not through unrelated bars).
- Show markers for: a child's birth (on the parent's bar), a marriage (on each spouse's bar), and death/current-age (gravestone or person icon + age at the end of the bar).
- Fade a bar's uncertain portions instead of drawing a hard edge:
  - An "about"/estimated birth or death date fades ±25 years around the recorded value (Gramps' own ±50-year uncertainty convention for such dates).
  - When only a birth or only a death date is known at all (not approximate — simply absent), the whole bar fades across a single-sided 50-year window anchored at the known date.
  - When neither birth nor death is known, no bar is drawn for that person (their row and connector lines still appear).
- On narrow viewports (<560px), restack each row so the name and dates sit on one line above a full-width bar, instead of a fixed left-hand name column.
- Treat a person without a death event as deceased (unknown death date) when born more than 100 years ago, instead of drawing a bar to today.
- Recognise "before"/"after"/range/span dates, compute ages from full dates, key rows by tree position (pedigree collapse).
- Show the central person's children as one descendant generation, scroll to the central person on open.
- Align fonts, axis style, colours (`categoricalColors`), symbols and strings with the other charts; add zoom buttons, Ctrl/⌘ + wheel zoom, accessibility and `direction="ltr"` (maintainer review, PR #1389).
- Reuse existing conventions: ancestor ancestor-rule data fetching, zoom/pan, click-to-navigate, hover-preview, and the "Max Ancestor Generations" / "Name Display Format" preferences already shared by the other tree-chart tabs.

## Capabilities

### New Capabilities

- `family-tree/lifespan-timeline`: the Lifespans tab — rendering ancestors as lifespan bars on a shared time axis, generation clustering, uncertain/missing-date fading, interaction (zoom/pan/click/hover), and responsive (mobile) layout.

### Modified Capabilities

(none — no existing capability's spec'd behavior changes; this only adds a new tab/view)

## Impact

- New files: `src/charts/LifespanChart.js` (D3 rendering), `src/components/GrampsjsLifespanChart.js` (Lit wrapper). There is no view class; the chart is an entry in `chartDefinitions`.
- Modified: `src/views/treeChartDefinitions.js` (the `lifespan` definition), `src/treeDefaults.js` (register the `lifespan` tab), `src/views/GrampsjsViewTree.js` (tab bar entry), `src/views/GrampsjsViewSettingsUser.js`, `lang/en.json` (new strings).
- No backend/API changes; reuses the existing `/api/people/` ancestor-rule fetch plus one extra batched `/api/events/` call for family (marriage) events.
- No data migrations. Purely additive UI; no existing view's behavior changes.
