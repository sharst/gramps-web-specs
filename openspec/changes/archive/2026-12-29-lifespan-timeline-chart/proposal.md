# Proposal

## Why

Gramps Web's existing tree views show relationships but not how family members' lives overlap in time. This change adds a "Lifespans" tab to show the selected person, their ancestors, and their children on one shared time axis.

## What Changes

- Add a "Lifespans" tab to the Family Tree view. Show the selected person and ancestors up to the configured generation limit, plus the selected person's children as one descendant generation.
- Plot people as lifespan bars on a shared, zoomable time axis, grouped by generation, with labels and parent-child connectors.
- Mark marriages, children's births, and death or current age on the relevant bars.
- Visually communicate approximate, incomplete, and unknown birth or death dates; omit bars when neither date is usable while retaining the person's row and relationships.
- Handle uncertain date forms and calculate ages from complete dates. Treat a person without a death event and born more than 100 years ago as having an unknown death date.
- Provide a responsive layout, navigation and person previews, zoom controls, and keyboard accessibility consistent with the other tree charts.
- Reuse the Family Tree's generation and name-display preferences.

## Capabilities

### New Capabilities

- `family-tree/lifespan-timeline`: the Lifespans tab, including lifespan bars, generation grouping, date uncertainty, interaction, and responsive layout.

### Modified Capabilities

(none — no existing capability's spec'd behavior changes; this only adds a new tab/view)

## Impact

- Adds a chart to the Family Tree view and integrates it with the existing chart preferences and translations.
- No new backend/API behavior; uses existing people and family-event data.
- No data migrations. Purely additive UI; no existing view's behavior changes.
