| Field | Value |
|---|---|
| Type | Decision |
| Status | Proposed |
| Date | 2026-11-07 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/utils/event_status.py` (`write_event_status`), `celldetective/measure.py` (`interpret_track_classification`), `celldetective/gui/classifier_widget.py` |

## Context
On `dev` (`e5ce790`), the meaning of `status_<event>` depends on how the event was found:
- Model route, and the annotators: a 0 then 1 step built from class and time (`write_event_status`).
- Condition route, transient event: a smoothed step, with the raw values moved to `inst_status_<event>`.
- Condition route, irreversible event or unique state: the raw per-frame result of the condition, which can flicker 0/1 even for a class 0 cell.

## Decision
`status_<event>` is always the step built by `write_event_status`. On every condition route, the raw per-frame result is kept as `inst_status_<event>`.

## Rationale
The maintainer chose this option. Plots, survival and the annotators then read one meaning, whatever the route.

## Alternatives
- Rebuild the status and discard the raw values: not chosen, because the raw values are useful to check a condition.
- Keep the raw values in `status_<event>` and document it: not chosen.

## Consequences
- Tables written by earlier versions with the irreversible or unique-state options hold raw values in `status_<event>` and no `inst_status_<event>`.
- `classify_transient_events` already writes `inst_status_`, so the three options will share one convention.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
