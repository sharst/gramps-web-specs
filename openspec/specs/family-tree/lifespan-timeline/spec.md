# lifespan-timeline Specification

## Purpose

Lets a user see their ancestors' lifespans plotted on one shared time axis, so overlapping lives, generation gaps, and ages at key family events are visible at a glance.

## Requirements

### Requirement: Lifespans tab in the Family Tree view
The Family Tree view SHALL offer a "Lifespans" tab alongside its existing Ancestor Tree, Descendant Tree, Hourglass Graph, Relationship Graph, and Fan Chart tabs.

#### Scenario: Tab is available for any person
- **WHEN** a user opens the Family Tree view for any person who has a home person configured
- **THEN** a "Lifespans" tab is shown in the tab bar and can be selected

### Requirement: Ancestor scope
The Lifespans tab SHALL show the selected person and their ancestors up to the "Max Ancestor Generations" setting shared with the other tree-chart tabs. It SHALL also show the selected person's children as one descendant generation, but SHALL NOT show further descendants.

#### Scenario: Default depth
- **WHEN** a user opens the Lifespans tab without having changed the preference before
- **THEN** the selected person and three ancestor generations are shown: their parents, grandparents, and great-grandparents

#### Scenario: Changing the depth
- **WHEN** a user changes "Max Ancestor Generations" in the tab's Preferences dialog
- **THEN** the chart refetches and redraws showing that many ancestor generations

### Requirement: Generation clustering
Ancestors SHALL be grouped into one visual cluster per generation, ordered from the oldest generation at the top to the selected person at the bottom. Each cluster except the selected person's own row SHALL be preceded by a dashed divider line and a label naming the generation. The selected person's own row is labeled "Central Person", and the central person's children, shown below them, are labeled "Children".

#### Scenario: Multiple ancestors in the same generation stay together
- **WHEN** a person has two or more recorded grandparents
- **THEN** all of that generation's people are drawn as a contiguous block of rows under one "Grandparents" divider, not interleaved with rows from another generation

#### Scenario: Label sequence
- **WHEN** generation labels are shown from the selected person upward
- **THEN** they read "Parents", "Grandparents", "Great-grandparents", "Ancestors, generation 4", "Ancestors, generation 5", and so on

#### Scenario: Plain translation keys
- **WHEN** a generation label is shown
- **THEN** it is a complete string that a translator can translate as a whole, without fragments such as ordinal suffixes or a "%s great-grandparents" pattern, which languages that build these words differently cannot translate; "Parents" and "Children" are the Gramps strings, which translate correctly here, and "Central Person", "Grandparents", "Great-grandparents" and "Ancestors, generation %s" are plain frontend keys with no translation context

#### Scenario: Heading style
- **WHEN** a generation label is shown
- **THEN** it is set in the normal chart label style, not uppercase or letter-spaced

#### Scenario: Generation label beyond great-grandparents
- **WHEN** the configured depth reaches a fourth or later ancestor generation
- **THEN** its divider label is "Ancestors, generation N" with N the number of the generation, counting the parents as generation 1

### Requirement: Lifespan bar rendering
Each person with at least one known birth or death date SHALL be drawn as a horizontal bar spanning their lifetime on the shared time axis, using the same neutral background used for person boxes in the other tree charts, with a single colored line along the bottom of the bar indicating the person's recorded sex using the app's existing sex-color convention.

#### Scenario: Living person's bar extends to today
- **WHEN** a person has no recorded death event and was born at most 100 years ago
- **THEN** their bar is drawn from their birth date to the current date, with a square right end and a small "current age" marker

#### Scenario: Long-ago birth without a death event is treated as deceased
- **WHEN** a person has no recorded death event and their birth date lies more than 100 years in the past (the living age limit)
- **THEN** they are treated as deceased with an unknown death date: no bar extends to today, no "living" marker and no age are shown, and the bar follows the "birth known, death unknown" fade

#### Scenario: Living person without a birth date
- **WHEN** a person has no death event and no birth date
- **THEN** no bar is drawn from the chart's left edge; the person is handled as "neither date known"

#### Scenario: Ages are computed from full dates
- **WHEN** an age is shown (age at death, current age, a parent's age at a child's birth, a marriage age)
- **THEN** it is computed from the complete dates, so it is one year lower if the birthday had not yet been reached in the reference year

#### Scenario: Approximate ages are marked
- **WHEN** a death or current age is computed from a birth or death date that fades (an "about", estimated, "before", "after", range or span date)
- **THEN** the age is shown with a leading "~"; a parent's age at a child's birth is currently shown without this prefix

#### Scenario: Years of a person without any date
- **WHEN** a person has no birth date and no death date
- **THEN** no years are shown next to the name (not "?–", which reads as living)

#### Scenario: Deceased person's bar ends at death
- **WHEN** a person has recorded birth and death dates
- **THEN** their bar ends at that date with a rounded right end and a gravestone marker showing their age at death

#### Scenario: Birth date unknown, death date known
- **WHEN** a person has a recorded death date but no usable birth date
- **THEN** their bar ends at the death date without an age or a death marker

### Requirement: Parent-child connector lines
For every parent-child relationship among the displayed people, a dashed vertical line SHALL connect the parent's bar to the child's bar at the child's birth date, touching the border of each bar that actually faces the other rather than crossing through either bar's interior.

#### Scenario: Line anchors to the correct parent
- **WHEN** a child has two displayed parents in different rows
- **THEN** one connector line is drawn from each parent's bar to the child's bar, each starting and ending exactly at the two bars' facing borders

#### Scenario: Line does not visibly cross an unrelated bar
- **WHEN** a connector line's vertical path passes behind a third person's bar that sits between the two connected rows
- **THEN** the solid part of that bar occludes the line; the line may remain visible through faded portions

### Requirement: Marriage and child-birth markers
A person's bar SHALL show a marker for the first recorded marriage event in each family when its date falls within the bar's span. For each of their children shown in the chart with a birth date inside the bar, it SHALL show a birth marker and, when calculable, the parent's age.

#### Scenario: Marriage marker shown
- **WHEN** a person has a family with a recorded marriage date that falls within their own lifespan
- **AND** that marriage is the first marriage event in the family's event list
- **THEN** a marriage marker is drawn on their bar at that date

#### Scenario: Several marriage events in one family
- **WHEN** a family has more than one marriage event
- **THEN** only the first marriage event is considered for a marker, and no marker is drawn for that family if that event has no usable date

#### Scenario: Close child-birth markers show no age
- **WHEN** the birth markers of several children on one parent's bar are so close that their age labels would overlap
- **THEN** only the birth symbol is shown where the next marker is too close, and its hover title shows the child's name and, when calculable, the parent's age at that birth

#### Scenario: Child-birth marker shown
- **WHEN** one of a person's children is also displayed in the chart with a known birth date falling within the parent's bar
- **THEN** a marker is drawn on the parent's bar, inside its bounds, and the parent's age at that date is shown when calculable and there is room

### Requirement: Fading for approximate dates
When a birth or death date is recorded with Gramps' "about" modifier or "estimated" quality, the bar SHALL fade across a 50-year window centered on that date (25 years either side) instead of showing a hard edge there. When both the birth and death dates are approximate, the bar SHALL fade in from 25 years before the birth date to the midpoint between birth and death, then fade out from that midpoint to 25 years after the death date.

#### Scenario: Only the birth date is approximate
- **WHEN** a person's birth date has the "about" modifier and their death date is exact
- **THEN** the bar's left portion fades in across the 50-year window around the birth date, and the rest of the bar is solid up to the exact death date

#### Scenario: Before, after, range and span dates
- **WHEN** a date has the "before" or "after" modifier, or is a range or span
- **THEN** "before" and "after" get the one-sided fade (fading away from the known side), and ranges and spans fade across their full extent, instead of being drawn as exact dates

#### Scenario: Fade keeps the outline
- **WHEN** a bar has a faded (uncertain) portion
- **THEN** only the bar's fill fades; the outline stays visible and is drawn dashed along the uncertain part, so it is clear the person existed and only the date is uncertain

#### Scenario: Both dates are approximate
- **WHEN** both a person's birth and death dates are "estimated"
- **THEN** the bar fades in from 25 years before the birth date toward the birth-death midpoint, and fades out from that midpoint to 25 years after the death date, with no fully solid span

### Requirement: Fading when only one date is known
When only one exact endpoint is known for a person not treated as living, the bar SHALL fade across a 50-year window extending from that endpoint. A person born at most 100 years ago with no death event is treated as living instead.

#### Scenario: Death known, birth unknown
- **WHEN** a person has no usable birth date but an exact death date
- **THEN** their bar's only visible span is the 50 years before that death date, fully solid at the death date and fully transparent 50 years before it

#### Scenario: Birth known, death unknown
- **WHEN** a person has an exact birth date and no usable death date, and either has an undated death event or was born more than 100 years ago
- **THEN** their bar's only visible span is the 50 years after that birth date, fully solid at the birth date and fully transparent 50 years after it

#### Scenario: Recent birth with no death event
- **WHEN** a person has a birth date at most 100 years ago and no recorded death event
- **THEN** they are treated as living and their bar extends to the current date

### Requirement: No bar when neither date is known
When a person has neither a birth date nor a death date recorded, no bar SHALL be drawn for them, while their row (name, generation cluster position, and any connector lines to displayed children) SHALL still appear. The name label SHALL select the person on click and show the person preview on hover, so that a person without a bar can still be reached.

#### Scenario: Ancestor with no dated events
- **WHEN** a person in the displayed ancestor set has no birth or death event with a usable date
- **THEN** their name still appears in its row, and a connector line to any displayed child still reaches that row, but no lifespan bar is drawn

#### Scenario: Name of a person without a bar is clickable and focusable
- **WHEN** a user clicks the name of a person without a bar, or focuses it with the keyboard and presses Enter
- **THEN** the chart re-centers on that person, like a click on a bar; names of people with a bar are also clickable, but only the bar takes keyboard focus

### Requirement: Zoom, pan, and navigation
The chart's time axis SHALL support zooming and panning by mouse drag, Ctrl/⌘ + wheel and zoom buttons, and keep its zoom level when the chart redraws. Clicking a bar SHALL select that person, and hovering SHALL show the person preview.

#### Scenario: Zoom persists across redraw
- **WHEN** a user has zoomed into part of the time axis and then changes a preference that causes the chart to redraw
- **THEN** the chart redraws at the same zoom level and position rather than resetting

#### Scenario: Plain wheel scrolls, Ctrl/⌘ wheel zooms
- **WHEN** a user turns the mouse wheel over the chart, without or with Ctrl/⌘
- **THEN** without the modifier the container or page scrolls, and with it the time axis zooms

#### Scenario: Keyboard-accessible zoom controls
- **WHEN** a user navigates the chart controls using a keyboard
- **THEN** the zoom-in and zoom-out controls can be focused and activated to zoom the time axis

#### Scenario: Touch devices
- **WHEN** a user uses a touch device
- **THEN** touch gestures do not pan or zoom the axis (see the following requirement), but the zoom buttons work

#### Scenario: Ctrl/⌘ wheel at the zoom limit
- **WHEN** a user turns the wheel with Ctrl/⌘ over the chart while it is zoomed fully in or fully out
- **THEN** the chart absorbs the event, and the browser does not zoom the whole page

#### Scenario: Zoom buttons
- **WHEN** a user presses a zoom in/out button of the chart
- **THEN** the time axis zooms around the center of the visible range, on mouse and on touch devices

#### Scenario: Click navigates
- **WHEN** a user clicks a bar other than the currently selected person's
- **THEN** the chart re-centers on that person, showing their own ancestors

#### Scenario: Hover shows a preview
- **WHEN** a user hovers a bar on a pointer-capable device
- **THEN** the standard person-preview popup opens anchored to that bar, and closes on mouse-leave

### Requirement: Native vertical scrolling on touch devices
On touch devices, the chart SHALL NOT intercept touch gestures for its own zoom/pan — a touch drag, whether it starts on a bar or on empty background, SHALL always behave as a normal vertical scroll of the chart's container when the chart is taller than the viewport. The time axis's zoom/pan is not reachable by touch at all (see the previous requirement); this is a deliberate trade-off, not a partial implementation.

#### Scenario: Vertical scrolling always works, regardless of touch start point
- **WHEN** the chart is taller than its container (more generations than fit on screen) and a user swipes vertically, whether the gesture starts over a bar or over empty background
- **THEN** the container scrolls vertically as a normal native scroll, uninterrupted by the chart's own interaction handling

### Requirement: Mobile layout
When the chart container is narrower than 560px, each row SHALL show the person's name and birth-death years on a single line above their bar, and the bar SHALL span the available width, instead of using a fixed left-hand name column.

#### Scenario: Name and years fit the available space
- **WHEN** the mobile layout is shown
- **THEN** the name and years are visually distinct, and a name too long for the available space is shortened so the line does not run off the screen

#### Scenario: Narrow viewport reflows the row
- **WHEN** the chart is rendered in a container narrower than 560px
- **THEN** each row's name and dates appear as one line directly above that row's bar, and the bar extends across nearly the full width of the container

### Requirement: No horizontal clipping or scrolling
The chart SHALL be fully visible within its container's width at every supported viewport size: no name, generation-cluster label, or bar may be cut off at the left or right edge, and the chart SHALL NOT cause its container (or the page) to scroll horizontally.

#### Scenario: Narrow viewport shows full content
- **WHEN** the chart is rendered in a container narrower than 560px
- **THEN** every generation label, person name, and bar is fully visible from its own left edge without being cut off, and no horizontal scrollbar appears on the chart or the page

#### Scenario: Chart renders before its container size is known
- **WHEN** the chart's component is first attached and its container's measured width is not yet available
- **THEN** the chart does not render at a placeholder width that could later clip or overflow once the real width is measured

### Requirement: Pedigree collapse
Each appearance of a person in the displayed family tree SHALL have its own row and bar, so that a person reached through multiple family relationships is represented once per tree position.

#### Scenario: Same ancestor reached by two paths
- **WHEN** a person appears twice in the displayed ancestor tree
- **THEN** the chart shows two name rows, each with its own bar and its own connector lines, not two name rows with a single bar

### Requirement: Start at the central person
When the chart opens, it SHALL scroll its container so that the selected (central) person's row is visible.

#### Scenario: Tall chart opens at the central person
- **WHEN** the chart has more generations than fit on screen and is opened
- **THEN** the central person's row is in view without scrolling, even when children are shown below it

### Requirement: Children of the central person
The chart SHALL show the central person's children as one descendant generation of rows below the central person. A separate descendants setting MAY control this.

#### Scenario: Children shown below the central person
- **WHEN** the selected person has children
- **THEN** each child is drawn as a row below the central person's row under a "Children" divider, with a bar when a usable birth or death date exists and a connector to the central person when the child's birth date is known

### Requirement: Visual consistency with other charts
The chart SHALL follow the visual conventions of the other tree charts and the Timeline.

#### Scenario: Fonts and sizes
- **WHEN** the chart is rendered
- **THEN** the SVG sets `font-family: 'Inter var', 'Gramps Symbols', sans-serif` and `font-size: 13`; names and labels use 13px and no text is smaller than 12px; names use weight 500 and dates weight 350

#### Scenario: Axis styling matches the Timeline
- **WHEN** the time axis is drawn
- **THEN** its font family, size, weight, text color, and stroke weight match the application's established timeline styling

#### Scenario: Event colours
- **WHEN** event markers are coloured
- **THEN** the colours follow the application's shared chart palette

#### Scenario: Symbols
- **WHEN** a birth, death or marriage marker is drawn
- **THEN** it uses the application's established chart symbols, including ⚭ for marriage

### Requirement: Accessibility and text direction
Bars SHALL be keyboard-focusable and have a role, and the SVG SHALL set `direction="ltr"`, as the other charts do.

#### Scenario: Keyboard focus on a bar
- **WHEN** a user tabs through the chart
- **THEN** each bar receives focus in turn, exposes a role and an accessible name, and Enter selects it like a click

### Requirement: Keyboard focus survives redraws
When the chart is rebuilt (for example when the marriage dates arrive after the first draw), the element that had keyboard focus, a bar or a name, SHALL get focus back in the rebuilt chart.

#### Scenario: Focused bar during a data update
- **WHEN** a bar has keyboard focus and the chart is redrawn
- **THEN** the same person's bar has keyboard focus afterwards

### Requirement: Controls clearance
The space reserved above the first row for the controls and the selected-person chip SHALL be derived from the measured height of those controls, not from a hard-coded value.

#### Scenario: Controls change height
- **WHEN** the controls wrap onto another line or change size
- **THEN** the top padding follows, and the first row stays clear of the controls

#### Scenario: Selected person appears after the first draw
- **WHEN** the selected-person chip is rendered only after the chart (once the person has loaded)
- **THEN** its height is taken into account as soon as it appears
