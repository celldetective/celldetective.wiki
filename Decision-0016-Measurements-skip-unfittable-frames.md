| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-03 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/measure.py` (`_apply_image_normalization`), `celldetective/preprocessing.py` (`UnfittableBackgroundError`) |

## Context
A fit background correction can be requested at measurement time. When too few background pixels are left in a frame, the fit used to return its starting values, which then divided the image. Making the fit raise an error fixed that, but one such frame would have stopped the whole measurement.

## Decision
The measurement carries on with the original, uncorrected frame for that channel, and warns, naming the frame and the channel. Corrections of the stack itself still stop with an error.

## Rationale
From the maintainer: skip the unfittable frames and add a clear warning, where skipping means using the original uncorrected frame.

## Alternatives
- Stopping the measurement: replaced by this decision.
- Setting the channel to NaN in that frame: implemented first on the branch from a misreading of "skip", and replaced by the maintainer.
- Dropping every row of the frame: not chosen.

## Consequences
- Cells keep their rows and every measurement in that frame.
- One column can hold corrected and uncorrected intensities, on different scales, and the table does not mark which is which. Only the log says so ([PRE-18](Feature-Preprocessing)).
- The warning is one log line per frame and channel, with no summary at the end of the measurement.

See [Preprocessing](Feature-Preprocessing), [Measurements](Feature-Measurements).
