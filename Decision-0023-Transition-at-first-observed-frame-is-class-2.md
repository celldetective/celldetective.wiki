| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-07 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/measure.py` (`estimate_time`, `classify_irreversible_events`), `celldetective/utils/event_status.py` (`event_status`), `celldetective/events.py` (`switch_to_events`), `celldetective/tracking.py` (`compute_first_detection`) |

> **Amended on 2026-11-08.** The rule stands when the arrival of the cell was not observed, but such a cell now has time -1 and status NaN ([Decision-0028](Decision-0028-Class-2-has-no-event-time)), not the first observed frame. When the arrival was observed, the change is an event at the time of the first detection ([Decision-0027](Decision-0027-Arrival-already-past-the-condition-is-an-event)). The event class therefore does depend on the first detection in that case, and survival reads the class of the reference only since [Decision-0029](Decision-0029-Survival-needs-an-observed-reference).

## Context
On `dev` (`e5ce790`), a transition at or before a cell's first observed frame is handled inconsistently:
- A class 0 time of 0 or less should be impossible: an event is seen as a change, which needs at least one observed frame before it. The code can still produce one (`estimate_time`, below), and `event_status` (`t0 > 0`) then gives the cell a status of 0 at every frame.
- Training augmentation already applies the rule: `random_time_shift` turns a class 0 shifted to a time `<= 0` into class 2 with time -1. The training loader (`cast_signals_into_training_data`) does not: it sets such times to -1 but keeps class 0.
- `switch_to_events` counts an event only when `t > 0` and `t - origin > 0`, so these cells, and events at exactly the first detection, leave survival without a warning.
- `estimate_time` caps the fitted time at the end of the movie but has no lower bound, so a cell can be class 0 with a negative time.
- Before fitting, `classify_irreversible_events` sets the status to 0 up to and including `t_firstdetection`. A cell positive from its first frame then fits as an event at its arrival.
- Several places work around `t0 > 0`: `t_first += 0.01` in `compute_first_detection`, the `0.1` fill in the event annotator, and the training loader, which sets times `<= 0` to -1 but keeps class 0.

## Decision
On the condition route, a class 0 time is always after the cell's first observed frame. A transition at or before a cell's first observed frame makes it class 2, with status 1 from that frame. This covers a fitted time `<= 0` or at the first frame, and a cell positive at its first observed frame. The step that forces status 0 before first detection is removed. The event class describes only the observed track. Whether the cell's duration is usable is decided by the reference event, `class_firstdetection`, in survival.

This is a rule about how the condition route places a change, not a ban on time 0. The maintainer, later: a time of 0 "can be valid for any event really, just very artefactual to the convention of the onset and the use of sigmoid fit". So survival accepts an event at time 0, and the first detection keeps time 0 for a cell first seen at frame 1 ([Decision-0025](Decision-0025-Time-0-is-a-valid-event-time)).

## Rationale
From the maintainer, on cells that arrive mid-movie: "if it comes from a side of the field of view then we probably have a left-censored observation, whatever its current state is. in the context of survival analysis hard to tell what duration this cell experienced before an event". That is, a cell that enters the frame from the side existed before it was first seen, so its history before that frame is unknown. `compute_first_detection` already makes that distinction: `class_firstdetection` is 2 for a cell present at frame 0 or first seen within `edge_threshold` of the border. Survival from `t_firstdetection` leaves those cells out.

## Alternatives
- Keep class 0 and count the status from `t0` inclusive (`>= 0`), clipping negative times to 0: not chosen.
- Keep class 0 at the arrival time: not chosen, because the event cannot be placed relative to the cell's real origin.

## Consequences
- A change at or before the first observed frame is class 2 and survival leaves it out as left-censored, unless it follows an observed arrival by at most one frame ([Decision-0026](Decision-0026-Faster-than-a-frame-is-a-fast-event)). An event at time 0 after the first observed frame is counted ([Decision-0025](Decision-0025-Time-0-is-a-valid-event-time)).
- The maintainer later asked for the same rule on the model and annotator routes ("go for consistency"). `resolve_unobserved_events` in `celldetective/utils/event_status.py` applies it after model detection, single and pair, and when an annotation is saved, with a warning in the annotator. The training loader applies it against the first observed frame of each sample.
- A cell that came in from the edge negative and later turns positive is still class 0. Its duration is usable only if survival uses `t_firstdetection` as origin, which excludes it through `class_firstdetection`. From frame 0 as origin, it counts as observed since frame 0, which it was not. This remains a user choice in the survival window.
- The time of these cells is set to the transition frame, not -1, so their status is 1 from it on. A class 2 cell with time -1 has status NaN ([Decision-0020](Decision-0020-Class-2-means-no-usable-event-time)).
- Reviewed with this change: the training loader makes an annotated event at or before frame 0 class 2, as `random_time_shift` does. The `0.01` in `compute_first_detection` is removed ([Decision-0025](Decision-0025-Time-0-is-a-valid-event-time)). The `0.1` prefill of the event annotator is kept: a class 0 prefill needs a time, and none exists.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
