| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-08 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/utils/signal_windowing.py` (`predict_events_sliding_window`), `celldetective/signals.py` (`_predict_events`) |

## Context
A track longer than the model window is scanned with overlapping windows, and each window can detect an event (EVT-1). The question was whether to keep every detection or only one.

## Decision
Each track gets one event, the earliest detected across windows, in `t_<event>`. The other detections are not kept.

## Rationale
The maintainer, on 2026-11-08: "only keep the earliest event indeed, since in this situation we are partitionning a single time series to discover a suppoedly single, irreversible event".

## Alternatives
- An extra column listing every distinct detected time: built on `fix/event-open-points` after a misunderstanding, then removed before any commit. The windows split one series that holds one event, so later detections are not further events.
- One row per event: not chosen, it changes the table schema and every reader.

## Consequences
The table schema does not change. One early false detection still replaces the real time, so EVT-1 stays a known limitation. Repeated events are a job for the condition route.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
