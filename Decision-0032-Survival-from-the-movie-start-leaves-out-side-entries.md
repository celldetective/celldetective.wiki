| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-08 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/events.py` (`compute_survival`) |

## Context
[Decision-0029](Decision-0029-Survival-needs-an-observed-reference) leaves a cell entering from the side out of survival from its first detection. Survival from the start of the movie reads no reference event, so such a cell was still counted.

## Decision
Without a reference, `compute_survival` leaves out a cell whose first detection is not class 0 and whose first observed frame is after frame 0. A cell present on the first frame is also class 2, and stays counted.

## Rationale
The maintainer, asked whether these cells should stay counted: "no we should not count them, see how they could be excluded". Earlier: "A cell entering a field of view from the side should not count because its first detection is unreliable."

## Alternatives
- Keep counting them, since this origin does not use the first detection: proposed, not chosen.

## Consequences
- Curves from the start of the movie change for tables with a `class_firstdetection` column, and can hold fewer cells.
- The rule uses the first detection, so a table without that column counts every cell.
- With another event as reference, a cell entering from the side is counted if that event was observed. The maintainer: "event might be good, say spreading then detaching".
- Pairs have no first detection and are not filtered.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
