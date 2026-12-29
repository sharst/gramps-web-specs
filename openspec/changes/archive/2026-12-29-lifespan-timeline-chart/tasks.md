# Tasks

## 1. Family Tree integration and data

- [x] 1.1 Add the Lifespans tab and shared chart preferences; verify the tab is selectable and preference changes are retained.
- [x] 1.2 Load the selected person, ancestors, one generation of children, and family event dates; verify relationships, marriage markers, and child data on a multigeneration tree.

## 2. Chart rendering and date handling

- [x] 2.1 Render generation groups, lifespan bars, event markers, and parent-child connectors; verify ordering and relationship placement on a multigeneration tree.
- [x] 2.2 Handle uncertain, partial, missing, and range dates, including ages calculated from full dates; verify with focused date-logic unit tests and a missing-date fixture.

## 3. Interaction and accessibility

- [x] 3.1 Implement time-axis zoom, navigation, person previews, and zoom persistence; verify mouse, wheel, button, selection, and preview behavior in the browser.
- [x] 3.2 Support keyboard interaction and preserve focus across redraws; verify focus, accessible names, and keyboard selection in the browser.
- [x] 3.3 Keep touch gestures available for native vertical scrolling while retaining zoom buttons; verify the chart's touch filtering and controls.

## 4. Responsive presentation and verification

- [x] 4.1 Add the narrow-container layout and shared chart styling; verify names, bars, and labels at desktop width and 375px without horizontal clipping.
- [x] 4.2 Run the Gramps Web test suite (2,605 tests), type check, lint, and formatting checks; verify the chart manually on desktop and at 375px.

## Verification and follow-up

- The feature was merged in PR [#1389](https://github.com/gramps-project/gramps-web/pull/1389). The latest comparison with the merged implementation did not verify browser visuals or keyboard accessibility, and did not include a real-phone retest after touch zoom was disabled. Retest native vertical scrolling on a real device before treating that behavior as fully verified.
- Mark uncertain child ages with `~`.
- Investigate hiding connectors behind the entire bar, including faded portions, if reasonably feasible.
- Show all marriage events and show a death marker even when age at death is unknown.
- Move mobile dates next to the person's name; decide whether this alignment applies only to the timeline or more generally.
- Make the TODAY line visually distinct from parent-child connectors; decide its exact styling.
- Hide overlapping symbols by priority: death, child birth, then marriage. Retain the earliest at equal priority, and make hidden events available in a touch- and keyboard-accessible on-demand summary.
