| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-07 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/measure.py` (`estimate_time`, `interpret_track_classification`, `classify_tracks_from_query`), `celldetective/gui/classifier_widget.py` (`r2_slider`) |

## Context
On `dev` (`e5ce790`), the R² threshold for the time fit defaults to 0.5 in the library and 0.75 in the GUI slider. The how-to guide `detect-an-event-with-conditions.rst` says 0.7.

## Decision
The default is 0.5 in the library, the GUI and the docs.

## Rationale
The maintainer chose 0.5, the library default. No further reason recorded.

## Alternatives
- 0.7, the value the guide states: not chosen.
- 0.75, the current GUI value: not chosen.

## Consequences
- In the GUI, more fits pass than before, so fewer cells are left unresolved (class 2 with status NaN after [Decision-0020](Decision-0020-Class-2-means-no-usable-event-time)), and some noisier times are accepted.
- The GUI's default event type is also "unique state", while `classify_tracks_from_query` defaults to irreversible. That remains a separate inconsistency.
