| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-08 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/events.py` (`compute_survival`) |

## Context
`compute_survival` read only the time of its reference event. A cell first seen near the edge of the field of view has `class_firstdetection` 2 but keeps its `t_firstdetection`, so it was counted from that time, although its first detection was not observed. [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2) assumed survival already excluded it.

## Decision
`compute_survival` gives no origin to a cell whose reference event is not class 0, even when it keeps a time. This holds for any reference event with a class column. The cell keeps its own event class and time in the table.

## Rationale
The maintainer: "A cell entering a field of view from the side should not count because its first detection is unreliable. it may still spread at a later time in which case we can record the spreading time but this is one that should not be included in survival study".

## Alternatives
None recorded.

## Consequences
- Survival from the start of the movie (reference 0) reads no reference event, so these cells are still counted there. Whether they should be is open: see "Open questions on consistency" in [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
- `measure_annotator` regenerates the first detection without the image shape for a table with no `status_firstdetection`, which skips the edge check and undoes this rule for those tables.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
