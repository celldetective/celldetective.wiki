| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-08 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/measure.py` (`_percentile_classes`, `classify_unique_states`) |

## Context
A positive unique state was class 2 with its first observed frame as time and a status of 1, the one exception left to [Decision-0028](Decision-0028-Class-2-has-no-event-time).

## Decision
A positive unique state is class 2 with time -1. Its status is empty, as for any class 2 without a time, and the per-frame result of the condition stays in `inst_status_<event>`.

## Rationale
The maintainer: "with a unique state, absolutely no reason to record an event time, could be -1".

## Alternatives
- Keep the first observed frame and record an exception: proposed, not chosen.

## Consequences
- The class alone says whether the state is positive (2) or negative (1). A track with nothing observed is also class 2 with time -1.
- Plots and colors built from `status_<event>` no longer show positive unique states. To see them, use `inst_status_<event>` or the class.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
