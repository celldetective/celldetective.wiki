| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-08 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/measure.py` (`_observed_tracks`, `_event_outcome`, `classify_irreversible_events`, `classify_transient_events`), `celldetective/utils/event_status.py` (`resolve_unobserved_events`), `celldetective/event_detection_models.py` (`cast_signals_into_training_data`) |

## Context
[Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2) makes a transition at or before a cell's first observed frame class 2. That is right when the arrival of the cell was not observed. It is not when the arrival was observed: the cell is absent on one frame, and on the next it is present and already past the condition. Both changes lie within the same frame interval. [Decision-0026](Decision-0026-Faster-than-a-frame-is-a-fast-event) first handled this in survival only, keeping class 2 and counting one frame.

## Decision
When a cell's first detection is class 0 and its first observed frame is that detection, a change at or before that frame is **class 0, with the time of the first detection**. Both events have the same onset, so the survival time from first detection is 0. The first detection itself is unchanged, as the detection frame minus 1 ([Decision-0025](Decision-0025-Time-0-is-a-valid-event-time)).

This applies to irreversible and transient events from conditions, event detection with a model, the event annotator and training sets. It does not apply to unique states, which have no onset.

## Rationale
The maintainer, on a cell appearing inside the field of view already past the condition: "if it appears in the middle of a field of view it's a valid observation but very fast transition, below one frame... issue here is video time resolution not high enough. this cell should count as a very fast duration in the survival function". The event time is the onset: "when did it happen in the recording". The two events are separate, and for this cell they happen at the same moment.

## Alternatives
- Class 2, counted in survival at one frame ([Decision-0026](Decision-0026-Faster-than-a-frame-is-a-fast-event)): implemented, then replaced. Two onsets that are the same moment would differ by a frame.
- The time halfway through the frame interval, for a duration of 0.5: proposed, not chosen. The maintainer asked for the same onset as the first detection.
- Moving the first detection to the detection frame: not chosen, see [Decision-0025](Decision-0025-Time-0-is-a-valid-event-time).
- Interval censoring of the delay between 0 and 1 frame: proposed, not chosen. It would change how every survival curve is computed.

## Consequences
- A class 0 time can now lie before the first observed frame, one frame before it. The statement in Decision-0023 that it is always after that frame holds only for a cell whose arrival was not observed.
- These cells make the survival curve drop at time 0. With two of three cells at duration 0, the curve starts at 0.33 (checked with `compute_survival`).
- They can be found afterwards: their event time equals `t_firstdetection`.
- A track restarted mid-field by a tracking failure, on a cell already past the condition, looks the same and counts as a duration of 0. How often this happens has not been measured.
- An annotation at or before the first observed frame of such a cell moves to the time of the first detection, without a warning.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
