| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-07 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/tracking.py` (`compute_first_detection`), `celldetective/events.py` (`switch_to_events`) |

## Context
The time of first detection is the detection frame minus 1, the last frame without the cell. A cell first seen at frame 1 therefore appeared at time 0. Two things rejected that time: survival counted an event only when `t > 0` and its duration only when above 0, and `event_status` needed `t0 > 0`. To get around them, `compute_first_detection` set that time to 0.01 (`db4385e3`, "avoid artefact in time of first detection estimate"). Since [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2), `event_status` accepts `t0 >= 0`, but survival still dropped events at time 0.

## Decision
The first detection keeps the detection frame minus 1, and time 0 is a valid event time. `compute_first_detection` no longer adds 0.01. Survival counts a class 0 event with `t >= 0`, and keeps a survival time of 0. A censored cell (no event, or cut by the observation window) still needs a duration above 0.

## Rationale
The maintainer chose to keep the minus-1 convention rather than move the time to the detection frame. On time 0: it "can be valid for any event really, just very artefactual to the convention of the onset and the use of sigmoid fit". Where it is an artefact, at or before a track's first observed frame, it is resolved before survival ([Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2)). Survival does not need to second-guess it.

## Alternatives
- The detection frame as the time of first detection: not chosen. Every duration from first detection would shift by one frame against released versions.
- Accept time 0 for the first detection only: first implemented, then dropped after the maintainer's remark above.
- Keep the 0.01: not chosen. It made a cell first seen at frame 1 the only one whose status was 0 at its time of appearance.

## Consequences
- Survival counts an event at time 0 when it is after the cell's first observed frame, for example a time of first detection of 0 used as an event. A class 0 time at or before the first observed frame is made class 2 on every route ([Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2)), unless the arrival of the cell was observed ([Decision-0027](Decision-0027-Arrival-already-past-the-condition-is-an-event)), which gives a survival time of 0.
- Tables written before keep 0.01 for those cells, a difference of 0.01 frame in their durations.
- A cell first seen at frame 1 has status 1 from frame 0, as any later appearance has status 1 from its frame minus 1.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
