# Tasks

Implementation already exists on branch `lifespan-timeline-chart` (PR #1389); this list documents it against the spec and tracks what's still open to actually ship it.

## 1. Tab integration and data fetching

- [x] 1.1 Register the `lifespan` tab in `src/treeDefaults.js` and add it to the tab bar in `src/views/GrampsjsViewTree.js`; verify the "Lifespans" tab appears and is selectable for any home person
- [x] 1.2 `GrampsjsViewLifespanChart` fetches ancestors via the shared `IsLessThanNthGenerationAncestorOf` rule at `Max Ancestor Generations + 1`, plus a batched `/api/events/` call for family (marriage) events; verify via network inspection that both requests fire and the marriage events populate

## 2. Bar rendering and generation clustering

- [x] 2.1 Sort ancestors by `(depth desc, ahnentafel-path asc)` and render one contiguous row-block per generation with a dashed divider + label above each (`generationLabel()` in `LifespanChart.js`); verify visually with a 4-generation test tree (all labels present, oldest generation on top)
- [x] 2.2 Draw each person's bar (neutral fill, sex-color bottom line, rounded end if deceased / square if living) and the gravestone/person "age" end marker; verify against Requirement "Lifespan bar rendering" scenarios
- [x] 2.3 Build parent→child connector lines from the tree's own father/mother references (not post-sort list adjacency) and anchor each to the facing bar border; verify a multi-generation tree's hover-preview parentage matches where its connector lines land

## 3. Markers

- [x] 3.1 Marriage marker drawn on each spouse's bar at the family's marriage date, inside the bar
- [x] 3.2 Child-birth marker + parent's age drawn on the parent's bar at each displayed child's birth date, inside the bar

## 4. Uncertain and missing-date fading

- [x] 4.1 ±25y fade window for an "about"-modifier or "estimated"-quality date (single-sided when only one end is approximate, two-sided fade-in-then-out when both ends are); verify against the "Fading for approximate dates" scenarios
- [x] 4.2 ±50y single-sided fade when only a birth or only a death date exists at all (no event on the other end); verify against the "Fading when only one date is known" scenarios
- [x] 4.3 No bar drawn when neither date is known, row and connector lines still present; verify against "No bar when neither date is known"
- [x] 4.4 Manual regression fixture added to the dev database (3 people covering the "death only", "birth only", and base cases) and confirmed rendering live in the browser

## 5. Interaction and preferences

- [x] 5.1 Zoom/pan via d3-zoom on the time axis, with zoom level persisted across redraws (same pattern as the other tree-chart components)
- [x] 5.2 Click-to-navigate (`pedigree:person-selected`) and hover-preview (`object:preview-show`/`-hide`) wired the same way as the other tree charts
- [x] 5.3 "Max Ancestor Generations" and "Name Display Format" preferences wired via their own getter/setter pair (required by the shared base class — a plain getter alone silently breaks the preference) and persisted to `appState.settings`
- [x] 5.4 Fixed touch-drag-on-a-bar only panning once (~20px) then stopping: root cause was every zoom-driven redraw destroying and recreating all bar DOM elements, which silently ends an in-progress touch sequence on some browsers when its target element is removed mid-gesture. Fixed by keying each bar's `<g>` by person handle and updating the existing `<path>`/`<rect>` in place instead of remove+recreate every frame. Confirmed fixed on a real device: horizontal panning now works whether the drag starts on a bar or on empty background.
- [x] 5.5 `touch-action: pan-y` (tried after 5.4) did not fix vertical scrolling either — confirmed the real cause is architectural: d3-zoom's `touchmoved` handler calls `event.preventDefault()` unconditionally for the whole duration of any gesture it captures, regardless of direction, which `touch-action` can't override (it happens at the JS level after dispatch). Decided with the user to disable touch entirely for the zoom behavior (`.filter(event => !event.type.startsWith('touch') && ...)`) rather than build a real gesture direction-lock — mouse-drag/wheel/dblclick zoom still work on desktop; touch devices get native (uninterrupted) vertical scrolling and lose touch pan/zoom of the time axis, a deliberate trade-off for this prototype stage. `npm run typecheck` and `npm test` (481/481) pass — **not yet re-verified on a real device**, needs a real-phone retest

## 6. Responsive mobile layout

- [x] 6.1 Below 560px width, stack name+years above a full-width bar instead of the fixed left-hand gutter; verify by resizing the preview to a 375px-wide viewport
- [x] 6.2 Reproduced the clipping live (375px viewport) and confirmed via console debugging: `GrampsjsChartBase`'s `#container` measures `offsetWidth` ~40px wider than the true viewport (`window.innerWidth`/`document.documentElement.clientWidth` both correctly report the real width) — a constant, viewport-size-independent +40px. Added a defensive clamp (`Math.min(container.offsetWidth, window.innerWidth)`) in `GrampsjsChartBase.handleResize()` so no chart's SVG is ever told to render wider than the real viewport.
- [x] 6.3 (superseded by 8.2: no longer occurs on current `main`) **Was not fixed**: the clamp in 6.2 did not remove the visible clipping — it only fixes the chart's own internal width math, while the clipping persists through what looks like a separate, pre-existing issue in the shared app-shell layout (reproduces identically on the pre-existing Ancestor Tree tab too, not Lifespan-specific). Needs its own focused investigation outside this change's scope (likely `GrampsjsView`'s host margin / `mwc-drawer` width interacting with container measurement timing on mobile) before this can be marked done.

## 7. Verification

- [x] 7.1 `npm run typecheck` passes
- [x] 7.2 `npm test` passes (481/481, no regressions)
- [x] 7.3 Manual browser verification of every spec scenario above against the Bauer–Voss demo tree (full 8/4/2/1 generation set) and the missing-date test fixture

## 8. Port to the new chart architecture

- [x] 8.1 Ported onto current `main` after upstream replaced `GrampsjsViewTreeChartBase`/per-chart view classes with the declarative `chartDefinitions` in `treeChartDefinitions.js` and a `FamilyGraph`-based `GrampsjsChartBase`: new `lifespan` definition (settings, request, render), tab in the pill toggle, `GrampsjsLifespanChart` fetches the marriage events itself, `LifespanChart` takes the `FamilyGraph` and uses the shared `formatChartName`, `chartPalette` and `isHoverDevice`. `npm test` (2581), typecheck and eslint pass.
- [x] 8.2 Verified on current `main` at 375px: the ~40px container-width inflation and the left-edge clipping (#1813) no longer occur, so the `GrampsjsChartBase` clamp and `overflow-x` workarounds were dropped.

## 9. Ship it

- [x] 9.1 Commit the fade/mobile rework (currently uncommitted on `lifespan-timeline-chart`) and push
- [x] 9.2 Rebase `lifespan-timeline-chart` onto current `main` — PR #1389 currently reports `mergeable: CONFLICTING`
- [x] 9.3 Reply to David on PR #1389 summarizing the fade/mobile changes made per his and Simon's discussion, and flag the connector-line-clutter open question again since it's still unresolved

## 10. Review feedback from David (PR #1389, 2026-12-19)

Each item implements the matching requirement in the spec; code references are to the review.

### Correctness
- [x] 10.1 Treat a person without a death event as deceased with unknown death date when born more than 100 years ago (`LIVING_AGE_LIMIT`), so no bar to today, no "living" icon, no age ~246, and the "birth known" fade applies (`LifespanChart.js` ~L315, ~L344)
- [x] 10.2 No bar from the chart's left edge for a living person without a birth date (~L329)
- [x] 10.3 Compute ages from full dates in both places (~L487, ~L529)
- [x] 10.4 Handle "before"/"after" (one-sided fade) and range/span dates (fade across their extent)
- [x] 10.5 Key lanes and bar groups by `node.id`; verify with a pedigree-collapse fixture (two rows, two bars)

### Visual consistency
- [x] 10.6 Set `font-family: 'Inter var', 'Gramps Symbols', sans-serif` and `font-size: 13` on the SVG; names/labels 13px, nothing below 12px (replace 9px child ages, 11px years/ages/headings)
- [x] 10.7 Axis: override font family and size as in `Timeline.js` L287–288; tick text weight 550, `--grampsjs-body-font-color-50`, 1.5px strokes
- [x] 10.8 Name weight 500, dates 350; on mobile keep name and years as separate text elements
- [x] 10.9 Generation headings in the normal label style (no uppercase, no letter spacing)
- [x] 10.10 Event colours from `categoricalColors` (`palette.js`); update the "matches Timeline" comments
- [x] 10.11 Birth/death/marriage symbols from `symbols.js` with the Gramps Symbols font instead of the MDI baby carriage, gravestone and ∞
- [x] 10.12 Chart-specific generation strings instead of `Parents`; labels "2nd great-grandparents", "3rd great-grandparents", ... instead of "Generation %s"; update `lang/en.json`

### Interaction
- [x] 10.13 Plain wheel scrolls; Ctrl/⌘ + wheel zooms the time axis
- [x] 10.14 Zoom buttons for the time axis (also for touch); check whether the axis can be built on `ChartCanvas`/`ChartViewport` for buttons and keyboard zoom, and set `zoomable` accordingly
- [x] 10.15 Scroll to the central person on open
- [x] 10.16 Shorten long names as in `personCard.js`, in the 220px column and on the mobile name/years line
- [x] 10.17 Make bars focusable with a role and accessible name; set `direction="ltr"` on the SVG

### Children of the central person
- [x] 10.18 Show one descendant generation below the central person via `treeRules(grampsId, ancestors + 1, 2)`; decide whether to add a descendants setting

### Optional
- [x] 10.19 Fade only the fill, keep the outline, dashed along the uncertain part (the fade itself stays)
- [x] 10.20 Keep the dashed parent lines for now; after 10.1–10.19, look at real trees and decide (e.g. highlight a person's lines on hover)

### Smaller things
- [x] 10.21 Derive the top padding in `GrampsjsLifespanChart.js` from the measured height of the controls instead of 112px
- [x] 10.22 Fix the `sortvalToDate` comment: it is just "Julian Day Number to Unix time" (JDN 2440588 = 1970-01-01)
- [x] 10.23 Tidy the abandoned thought ("pinch... no —") in the zoom filter comment (L610–618)
- [x] 10.24 After the changes: `npm test` (2581), `npm run typecheck`, eslint, verified in the browser on desktop and at 375px
- [x] 10.26 Unit tests for the date logic (`test/unit/lifespanChart.test.js`, 22 tests): ages from full dates, date extents, bar fades
- [x] 10.25 Committed (0d333a62) and pushed the review changes, replied to David on PR #1389

## 11. Second review round (PR #1389, 2026-12-19)

- [x] 11.1 Use plain `_('Parents')` and `_('Children')`; drop the "Lifespan chart" context; plain keys "Central Person", "Grandparents", "Great-grandparents" in `lang/en.json`, and remove the context keys
- [x] 11.2 Replace the ordinal fragments and "%s great-grandparents" by the complete string "Ancestors, generation %s"
- [x] 11.3 Several children born close together: show only the birth symbol where age labels would collide; the age as the title of the symbol (with the child's name)
- [x] 11.4 Show "~" before ages from before/after/range/span dates (`LifespanChart.js` ~L753)
- [x] 11.5 Make names clickable (select, hover preview); focusable only for people without a bar; draw the labels once, not every frame
- [x] 11.6 Absorb Ctrl/⌘ + wheel at the zoom limits, so the browser does not zoom the page
- [x] 11.7 Move `renderLifespanZoomControls` away from the comment of `renderConnectionControls` in `treeChartDefinitions.js`
- [x] 11.8 Restore keyboard focus after the chart is rebuilt
- [x] 11.9 No years for a person without birth and death dates, instead of "?–"
- [x] 11.10 Observe `#selected-person` for the top padding when it appears later
- [x] 11.11 Unit tests where logic is pure (`isUncertain`); lint, prettier, typecheck and tests pass (2605); checked in the browser (close child markers, name click, no years, focus restored)
- [x] 11.12 Committed (e51a0ca1) and pushed the code, replied to David on PR #1389

## Workflow follow-up

- This is a prototype PR under active maintainer discussion, not yet scheduled to merge — do not archive this change until PR #1389 actually merges into `gramps-project/gramps-web:main`.
- When archived, confirm the spec still matches the merged code (the maintainer may request changes during review that this spec would then need to reflect).
