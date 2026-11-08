| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-08 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/tracking.py` (`write_first_detection_class`, `interpolate_nan_properties`), `celldetective/utils/event_status.py` (`first_observed_frames`), `celldetective/measure.py` (`_start_event_classification`), `celldetective/event_detection_models.py` (`_first_observed_frame`) |

## Context
A cell first seen within `edge_threshold` of the border was class 2 and kept its detection time, against [Decision-0028](Decision-0028-Class-2-has-no-event-time). That time also served to hide the rows extrapolated before the cell appeared.

## Decision
The first detection of such a cell is class 2 with time -1. `status_firstdetection` is 0 before the first frame where the cell is present and 1 from it on, and is what now tells which rows are extrapolated.

## Rationale
The maintainer: "a cell entering from side can be class 2 and no time (-1)". Using the status to locate the cell is an implementation choice made to keep extrapolated rows hidden, not stated by the maintainer.

## Alternatives
- Keep the time and record an exception: proposed, not chosen.

## Consequences
- `status_firstdetection` of a class 2 cell is a presence flag, not the step of [Decision-0021](Decision-0021-Status-is-the-step-from-class-and-time), and is not NaN as in [Decision-0020](Decision-0020-Class-2-means-no-usable-event-time). A cell's presence was observed, even when its arrival was not.
- For a cell with a first detection time, the status becomes 1 on the last frame without the cell, and for a cell entering from the side on the first frame with it.
- Tables written before this change keep the time of such a cell, and are still read correctly.

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
