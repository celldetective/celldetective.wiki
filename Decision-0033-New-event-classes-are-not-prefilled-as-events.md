| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-08 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/gui/annotator_common.py` (`new_class_dialog`, `prefill_class`), `celldetective/gui/event_annotator.py`, `celldetective/gui/pair_event_annotator.py` |

## Context
The dialog creating an event class offered to prefill every cell as "event", writing time 0.1 on all of them. That number is not an onset, against [Decision-0028](Decision-0028-Class-2-has-no-event-time), and survival counted those cells as events.

## Decision
The dialog offers "no event", the default, and "else", both with time -1. An event gets its time from an annotation.

## Rationale
The maintainer agreed to the proposal to remove this prefill: "ok remove the prefill as you suggest".

## Alternatives
- Keep "event" with time -1: not chosen, a class 0 with no time is not an event.

## Consequences
Annotating most cells of a population as events now takes one correction per cell, where before each cell already was an event and only needed its time. Classes already written are unchanged.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
