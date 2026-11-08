| Field | Value |
|---|---|
| Type | Decision |
| Status | Superseded |
| Superseded by | [Decision-0027-Arrival-already-past-the-condition-is-an-event](Decision-0027-Arrival-already-past-the-condition-is-an-event) |
| Date | 2026-11-08 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/events.py` (`switch_to_events`, `compute_survival`) |

> **Superseded on 2026-11-08.** The cell it describes is now class 0 with the time of its first detection ([Decision-0027](Decision-0027-Arrival-already-past-the-condition-is-an-event)), so survival no longer has a special case for class 2. The rule on an unobserved reference moved to [Decision-0029](Decision-0029-Survival-needs-an-observed-reference).

## Context
[Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2) makes a transition at or before a cell's first observed frame class 2, with that frame as time, and survival left those cells out. That is right for a cell already past the condition on the first frame of the movie. It is not for a cell whose arrival was observed: not visible at one frame, and already past the condition at the next. Both events lie within the same frame interval, so its delay is between 0 and 1 frame. Survival also did not read the class of its reference event, so a cell entering the field of view from the side, class 2 for first detection but keeping its time, was counted from that time.

## Decision
- Survival from a reference event counts a class 2 cell as an event when its time is within one frame of an observed reference, with that duration (one frame for a first detection). The class, time and status columns do not change.
- `compute_survival` gives no origin to a cell whose reference event is not class 0, even when it keeps a time. The cell keeps its own event time in the table.

## Rationale
The maintainer, on a cell appearing inside the field of view already past the condition: "if it appears in the middle of a field of view it's a valid observation but very fast transition, below one frame... issue here is video time resolution not high enough. this cell should count as a very fast duration in the survival function".

On a cell entering from the side: "A cell entering a field of view from the side should not count because its first detection is unreliable. it may still spread at a later time in which case we can record the spreading time but this is one that should not be included in survival study".

## Alternatives
- Leave these cells out: first implemented, then dropped. It removes the fastest cells from the curve.
- Interval censoring of the delay between 0 and 1 frame: proposed, not chosen. It would change how every survival curve is computed.

## Consequences
- One frame is an upper bound on these delays, so they are slightly overstated.
- A cell already past the condition on the first frame of the movie stays out: its arrival was not observed.
- A first frame that comes later than one frame after the reference, for example hidden by a pre-event, stays out.
- Survival measured from the start of the movie (reference 0) does not use the first detection, so a cell entering from the side is counted there.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
