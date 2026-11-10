| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-08 |
| Rationale source | Mixed |
| Code | `celldetective/gui/interactive_timeseries_viewer.py` (`resolve_shifted_times`, `save_changes`), `celldetective/gui/event_annotator.py` (`save_trajectories`) |

## Context
The arrow keys of the interactive signal viewer shift event times. [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2) makes class 2 an event at or before the first observed frame, but the viewer did not apply it. Applying it on each key press would lose class 0 when a time is moved past the first frame and back.

## Decision
Shifts stay free while editing. When the table is saved, from the viewer or from the event annotator, the shifted events left at or before the first observed frame become class 2 with time -1, and the user is told how many.

## Rationale
The maintainer chose this option on 2026-11-08, among the three offered. The reason given with the option, that a time can be moved past the first frame and back, comes from the review that raised the point.

## Alternatives
- Stop the arrow keys at the first observed frame: not chosen. The user would set class 2 by hand.
- Leave the viewer exempt from Decision-0023: not chosen.

## Consequences
Until the table is saved, the viewer can show a class 0 event at or before the first observed frame. Only shifted tracks are checked, so older events in the table are not changed by saving.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
