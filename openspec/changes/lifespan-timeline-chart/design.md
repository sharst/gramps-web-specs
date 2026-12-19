# Design

## Context

> Update: since this was written, upstream moved the tree charts to declarative `chartDefinitions` and a `FamilyGraph`-based `GrampsjsChartBase`. The Lifespan chart now plugs in through its own entry in `treeChartDefinitions.js` and no longer has a view class; the mobile clipping described under Risks no longer occurs on current `main`.

Gramps Web's existing tree charts (Fan, Tree/Pedigree, Descendant, Hourglass, Relationship) share a common base class, `GrampsjsViewTreeChartBase`, which already provides: the ancestor/descendant GQL-rule data fetch, the "Max Ancestor/Descendant Generations" and "Name Display Format" preferences dialog, and the outer controls (home/back/person-details). Each chart's own D3 rendering lives in a pure function in `src/charts/*.js`, wrapped by a thin `GrampsjsChartBase`-derived component in `src/components/*.js` that handles zoom persistence across re-renders. This change follows that exact pattern rather than inventing a new one. See `proposal.md` for motivation.

## Goals / Non-Goals

**Goals:**
- Fit cleanly into the existing tree-chart architecture (base class, data flow, preferences, zoom persistence, click/hover event conventions) so the Lifespans tab behaves consistently with its siblings.
- Make uncertainty in the underlying genealogical data visible (fading) rather than silently rendering a confident-looking bar from incomplete data.

**Non-Goals:**
- Descendant lifespans, or any view other than the selected person's ancestors.
- A real "living" check against the backend (`/api/living/`); a fixed age limit is used instead (see Decisions).
- New backend/API behavior — the chart composes two calls the API already exposes.

## Decisions

**Generation clustering over per-branch interleaving.** An earlier iteration placed each parent directly above/below their child in traversal order, which scattered a single generation across multiple visual bands. This design instead sorts all ancestors by `(generation depth desc, ahnentafel-path-string asc)` so every member of a generation forms one contiguous block, oldest generation at the top. The ahnentafel-style path string (`p`, `pf`, `pm`, `pff`, ...) that `charts/util.js`'s `getTree` already assigns gives a stable, cheap sort key without extra bookkeeping.

**Parent→child edges built from tree structure, not list position.** Connector lines are derived directly from each tree node's `children[0]`/`children[1]` (father/mother) references captured during the same traversal that builds the node list, rather than inferring an edge from which nodes end up adjacent after sorting. This was a deliberate fix after an earlier version occasionally drew a line to the nearest row instead of the true parent when the visual order didn't match the biological one.

**Occlusion instead of line-clipping for connector overlap.** When a connector's vertical path would cross through an unrelated person's bar (common within a generation cluster, e.g. a line from a grandparent down to a grandchild passing the grandparent's own spouse's row), the line is drawn *behind* the bars (z-order) rather than computing where to clip it. Opaque bars naturally occlude the hidden segment. This is simpler than path-clipping and was confirmed sufficient once bars became fully opaque (see next decision) — it was not sufficient before, when bars used partial opacity.

**Uncertainty expressed as fades to the page background, not partial bar opacity.** Bars are drawn at full opacity in the app's neutral "bubble" background color (matching the other tree charts' person boxes); uncertain portions are overpainted with a linear gradient from the *page* background color to transparent, so they visually recede into the surrounding page rather than just looking like a dimmer bar. Two directional gradients (`fade-in`, `fade-out`) cover every case (approximate-date window, single-sided missing-date window, and the two-sided both-approximate case, which composes one of each).

**±25y / ±50y windows sourced from Gramps' own convention**, per the PR discussion with the maintainer: Gramps treats an "about"/estimated date as carrying ±50 years of uncertainty by default; this change reuses that number (25 either side) rather than inventing its own threshold, and extends it one-sided (50 years total) for the "only one date known at all" case.

**Mobile breakpoint computed from chart width, not CSS media query.** Because the chart is a server-rendered SVG whose layout (margins, lane height, label position) depends on more than CSS (e.g. the left name-gutter width feeds directly into the D3 scale's pixel range), the `<560px` breakpoint is evaluated once per render from the measured container width (already plumbed through as `bboxWidth`) rather than via a stylesheet breakpoint, keeping the single existing rendering path branching internally instead of maintaining two parallel templates.

**Living age limit instead of "no death event means alive" (review 19.12.).** A person without a death event is treated as living only if born at most 100 years ago (`LIVING_AGE_LIMIT = 100`); anyone older is treated as deceased with an unknown death date and gets the one-sided "birth known" fade, as Connect's Family Timeline does. A living person without a birth date gets no bar (handled as "neither date known"). This replaces the old `death_ref_index === -1` convention, so the former "no real alive signal" risk is gone.

**Ages from full dates.** All ages (death, current, parent at child's birth, marriage) are computed from full dates (year, month, day), not by subtracting years, to avoid being off by one before the birthday.

**More date types.** "Before"/"after" get the one-sided fade; ranges and spans fade across their extent. Only "about" and "estimated" were recognised before.

**Fade the fill only, keep the outline.** The fade no longer paints the page background over the whole bar including its outline. Only the fill fades, and the outline stays, dashed along the uncertain part. This makes clear the person existed and only the date is uncertain. It changes the earlier decision "uncertainty expressed as fades to the page background": that decision stays for the fill, but no longer applies to the stroke.

**Rows and bars keyed by `node.id`.** `getTree` keeps duplicates (pedigree collapse), so lanes and bar groups are keyed by tree position, not by handle. This also fixes the keyed join of bar `<g>` elements from the touch fix.

**Wheel scrolls, Ctrl/⌘ + wheel zooms; zoom buttons.** The chart scrolls vertically, so the plain wheel scrolls and only Ctrl/⌘ + wheel zooms the time axis. Zoom buttons also give touch users a zoom, which the touch exclusion from d3-zoom had removed. Whether the axis can sit on the shared `ChartCanvas`/`ChartViewport` (which would also provide buttons and keyboard zoom for free) is open; if it doesn't fit a 1D time zoom, the chart provides its own buttons.

**Children of the central person.** One descendant generation is shown below the central person, with the same data request as the hourglass chart (`treeRules(grampsId, ancestors + 1, 2)`), and optionally a descendants setting.

**Visual alignment with the other charts and the Timeline.** SVG font `'Inter var', 'Gramps Symbols', sans-serif` at 13px (minimum 12px); the axis overrides font family and size and uses weight 550, `--grampsjs-body-font-color-50` and 1.5px strokes, as `Timeline.js` does. Colours come from `categoricalColors` in `palette.js`, symbols from `symbols.js`. Name weight is 500 and date weight 350, as separate text elements on mobile. Headings use the normal label style.

**Strings (updated after the second review).** The generation labels are plain keys: "Parents" and "Children" are the Gramps strings, which translate correctly here, and "Central Person", "Grandparents", "Great-grandparents" and "Ancestors, generation %s" are frontend keys with no translation context. Ordinal fragments and "%s great-grandparents" were dropped, since a translator cannot translate fragments and languages that build these words differently (German "Ururgroßeltern") cannot translate the pattern. The earlier decision for chart-specific context keys is superseded. The next paragraph describes it and is kept only as history.

**Chart-specific strings (superseded).** The generation labels no longer reuse the generic `Parents` string; they use their own keys. Generations after "Great-grandparents" are labeled "2nd great-grandparents", "3rd great-grandparents", ... (not "Generation N"). Ordinal formatting has to work per language, so the label is a translatable key with an ordinal placeholder.

**Controls clearance from measurement.** The top padding that keeps the first row clear of the controls comes from the measured height of those controls, not from 112px.

**Accessibility.** Bars are focusable, have a role and an accessible name, and Enter selects. The SVG sets `direction="ltr"`.

**Scroll to the central person on open.** The central person is the last row, so the container scrolls to it when the chart opens.

**Close child markers.** Where the next marker on a bar is closer than the width of a label, only the birth symbol is drawn, and the age moves to the title of the symbol. A name label is also an interaction target, so people without a bar can be reached. The labels do not depend on the zoom, so they are drawn once, which also keeps their focus.

**Keyboard focus.** The chart rebuilds its SVG when its data or labels change. The component notes which bar or name has focus before an update and focuses the same element afterwards.

## Risks / Trade-offs

- **Connector-line density** → with more generations loaded, the dashed connector lines can read as visually busy, especially where several couples in one generation have children born close together in time. *Mitigation*: explicitly called out to the maintainer as a known rough edge in the PR; no UI fix has been agreed yet (see Open Questions).
- **Occlusion-based overlap handling is order-dependent** → it relies on bars being drawn after connector lines in the same SVG group stack; a future refactor that reorders drawing could silently reintroduce visible line-through-bar artifacts with no test catching it.
- **Mobile left-edge clipping (resolved on current `main`, see tasks 8.2)** — historical note: → on viewports ≤768px, `GrampsjsChartBase`'s `#container` measures `offsetWidth` a constant ~40px wider than the true viewport (`window.innerWidth`/`document.documentElement.clientWidth` are both correct), clipping roughly the first 40px of whatever renders flush to the left edge. Confirmed via live reproduction and console debugging that this is **not specific to the Lifespan chart** — the same inflated measurement occurs on the pre-existing Ancestor Tree tab — it's just invisible there because that chart centers its content instead of starting at the edge. *Mitigation so far*: clamped `containerWidth` to `Math.min(offsetWidth, window.innerWidth)` in `GrampsjsChartBase.handleResize()`, which is a correct defensive fix on its own but did **not** remove the visible clipping, meaning the clip itself comes from something else (most likely a CSS overflow/positioning effect in the shared view/app-shell layout, not the chart's own width math). Confirmed on a real device (not just emulation) that panning the chart never reveals the clipped text — it is a genuine visual clip, not a scrolled-away-by-default position. Unresolved; needs its own investigation outside this change's scope — see design Open Questions.
- **Touch-drag starting on a bar only panned ~20px then stopped (fixed)** → reported from a real device: panning worked continuously when a drag started on empty background between bars, but a drag started on a bar advanced only once by a small amount, requiring a new touch to advance again. `touch-action: none` (tried first) did not fix it. Root cause: every zoom-driven redraw fully removed and recreated **every** bar's DOM elements (`gBars.selectAll('*').remove()` then re-append); when the touch had started on a bar, destroying that exact element mid-gesture silently ends the browser's touch sequence (no more `touchmove`/`touchend` delivered for it), so only the first redraw tick's small movement ever registered. Fixed by keying each person's bar `<g>` by handle and updating the existing `<path>`/`<rect>` in place (a proper join) instead of removing and recreating it every frame — the DOM node the user is touching now survives redraws.
- **Touch zoom/pan vs. native vertical scroll are mutually exclusive, by design in d3-zoom** → once fixed, 5.4 above made horizontal touch-panning work reliably — which then revealed that d3-zoom's `touchmoved` handler calls `event.preventDefault()` unconditionally on every `touchmove` for the whole duration of any gesture it has captured, regardless of direction. `touch-action` CSS can't override this since it happens at the JS level, after the browser has already dispatched the event to d3-zoom. There is no way, with d3-zoom's built-in touch handling, to let it own horizontal drags while letting vertical ones fall through to the native scroll `#container` depends on for taller-than-viewport trees. *Decision (confirmed with the user)*: disable touch entirely for the zoom behavior (`.filter(event => !event.type.startsWith('touch') && ...)`), keeping mouse-drag/wheel/dblclick zoom for desktop. On touch devices the time axis itself is no longer pannable/zoomable by touch — only vertical scrolling through generations — since that matters more than inspecting a narrower date range on mobile, and the default view already shows the full span. A real per-gesture direction lock (track the first touchmove, hand off to d3-zoom only if horizontal-dominant) was considered and explicitly rejected for now as disproportionate effort for a still-under-review prototype; see Open Questions.

## Open Questions

- Whether the dashed parent lines need to be calmer. David finds them OK for now. Their weakness is that they pass behind every row between parent and child, so it is not always clear where they end. Re-evaluate on real trees after the review points are done, then decide, e.g. highlight a person's lines on hover.
- Whether the time axis fits the shared `ChartCanvas`/`ChartViewport` (1D zoom) or needs its own buttons and keyboard handling.
- Ordinal label format for "2nd/3rd/... great-grandparents" across languages.
- How to reduce connector-line clutter at higher generation counts (hide on non-hover? a different visual language entirely?) — raised with the maintainer, no decision yet.
- Whether touch users actually miss the ability to zoom/pan the time axis once this ships (disabled per the decision above) — if so, a real direction-locked gesture implementation would need its own design pass.
