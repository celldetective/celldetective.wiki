| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-08 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/measure.py` (`_event_outcome`, `classify_irreversible_events`), `celldetective/utils/event_status.py` (`resolve_unobserved_events`, `event_status`) |

## Context
[Decision-0020](Decision-0020-Class-2-means-no-usable-event-time) and [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2) gave a class 2 cell positive from its first observed frame that frame as time, so that its status would be 1. That number is not an onset: a cell already past the condition on the first frame of the movie may have changed at any time before it.

## Decision
The time column only holds onsets. A change that was not observed is class 2 with time -1 and status NaN, on every route. The per-frame result of a condition stays in `inst_status_<event>`.

## Rationale
The maintainer, on a first frame stored as the time of a class 2 cell: "i think it's dangerous and will be mistaken for an offset. we usually use survival function to represent spread fraction. otherwise single-cell status traces can be monitored".

## Alternatives
- Keep the first observed frame and document it as "not an onset": proposed, not chosen, see Rationale.
- Time -1 with a status of 1: not possible while the status is built from class and time ([Decision-0021](Decision-0021-Status-is-the-step-from-class-and-time)).

## Consequences
- A plot built from `status_<event>` no longer counts these cells, although they are past the condition. Traces of such cells are read from `inst_status_<event>`.
- A cell positive from the start and a track that could not be resolved now have the same class, time and status. Only `inst_status_<event>` tells them apart. [Decision-0020](Decision-0020-Class-2-means-no-usable-event-time) expected a difference in time and status.
- `event_status` still gives the step to a class 2 cell with a time. Tables written before this change can hold such cells.

Unique states and cells entering from the side were left out of this decision, and now follow it: [Decision-0030](Decision-0030-A-unique-state-has-no-event-time), [Decision-0031](Decision-0031-A-cell-entering-from-the-side-has-no-first-detection-time).

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
