# Design

## Context

The Family Tree view provides a shared chart shell and family-tree data model. The Lifespans chart integrates as a chart definition, uses the family graph for relationships, and renders its time-based visualization in a dedicated chart component. Family and event data already exposed by the application supplies marriage dates.

See [proposal.md](./proposal.md) for the motivation and [spec.md](./specs/family-tree/lifespan-timeline/spec.md) for the behavior contract.

## Goals / Non-Goals

**Goals:**
- Integrate with the existing Family Tree chart conventions for data, preferences, navigation, and person previews.
- Make uncertain and incomplete dates visually distinguishable without implying more precision than the source data provides.
- Keep the time axis usable across desktop and narrow chart containers while preserving vertical navigation through generations.

**Non-Goals:**
- Showing descendants beyond the selected person's children.
- Determining whether a person is alive through a separate backend service.
- Introducing new backend behavior or data migrations.

## Decisions

**Use generation clusters rather than interleaving family branches.** Grouping rows by generation keeps each generation visually contiguous and makes the chart easier to scan. Within a generation, use a stable tree-position ordering. Represent each occurrence in the tree separately so pedigree collapse does not merge distinct rows.

**Build connectors from family relationships, not visual adjacency.** Derive parent-child edges from the family tree structure before sorting rows. This preserves the correct relationship when visual order differs from traversal order. Connectors are drawn behind bars; opaque portions cover crossing segments, but faded portions can let them show through.

**Use a shared time axis and preserve zoom across redraws.** The time scale makes lifespan overlap and ages at family events comparable. Keep its zoom state when data or labels change. Plain wheel input remains available for scrolling; Ctrl/Command-wheel and buttons zoom the time axis. On touch devices, do not capture gestures for chart zoom so vertical scrolling remains native; zoom buttons remain available.

**Represent date uncertainty with fades and an outline.** Use the application's neutral chart fill and fade uncertain portions through transparency. Approximate dates use a 50-year window centered on the recorded date; a single known endpoint uses a 50-year window extending from that endpoint. Range and span dates use their full extent, while before/after dates fade in the direction of uncertainty. Keep the outline visible and dashed in uncertain portions to distinguish uncertainty from absence.

**Use a fixed age limit when death is unknown.** Without a death event, treat a person as living only when their known birth date is within the last 100 years. An older person is shown with an unknown death date rather than a bar extending to the present. This avoids inferring that a person is still alive solely because a death event is missing, without adding a separate living-status request.

**Include one descendant generation.** Show the selected person's children below the central-person row, using the existing family-tree relationship data. This supports parent-at-child-birth context while limiting the chart's scope.

**Branch layout by measured chart width.** Below 560px, place each name and date line above a full-width bar. Determine the layout from the measured chart width because the chart's time scale and label area are part of the same rendered layout.

**Follow shared visual and interaction conventions.** Use the established chart typography, palette, symbols, and event colors. Keep bars and relevant names interactive and keyboard accessible; preserve focus when data-driven redraws replace chart content. Derive space above the chart from the measured controls rather than a fixed padding value.

## Risks / Trade-offs

- **Connector density** → lines can become visually busy in trees with many generations. Reassess with real use; any change to their visual treatment should preserve clear parent-child relationships.
- **Touch zoom is unavailable** → touch gestures are reserved for native vertical scrolling, so users cannot pan or zoom the time axis with gestures. Zoom buttons remain available.
- **Faded bars do not fully occlude connectors** → lines are drawn behind bars, but can show through transparent portions. Revisit this trade-off if those crossings cause confusion.
