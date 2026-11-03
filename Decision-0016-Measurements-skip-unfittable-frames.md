| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-03 |
| Rationale source | Mixed |
| Code | `celldetective/measure.py` (`_apply_image_normalization`), `celldetective/preprocessing.py` (`UnfittableBackgroundError`), `celldetective/extra_properties.py` (`intensity_radial_gradient`) |

## Context
A fit background correction can be requested at measurement time. When too few background pixels are left in a frame, the fit used to return its starting values, which then divided the image. Making the fit raise an error fixed that, but one such frame would have stopped the whole measurement.

## Decision
The measurement carries on and warns, naming the frame and the channel. The correction is skipped by setting that channel to NaN in that frame. Corrections of the stack itself still stop with an error.

## Rationale
From the maintainer: skip the unfittable frames and add a clear warning.

Leaving out only the channel, rather than the whole frame, is an implementation choice that the maintainer did not state. The reasoning, as an inference: the cells of that frame keep their rows, their morphology and their other channels, so tracks stay continuous, and a missing value says what happened.

## Alternatives
- Stopping the measurement: replaced by this decision.
- Measuring the frame uncorrected: rejected, as it would mix corrected and uncorrected intensities in one column with nothing to tell them apart.
- Dropping every row of the frame: not chosen, for the reasoning above. To be confirmed by the maintainer.

## Consequences
- All 32 extra properties run on such a channel, with and without a border distance, once `intensity_radial_gradient` returns NaN for an empty channel. This was a one-off sweep. Isotropic intensities come out NaN.
- Haralick features on that channel log an error and their columns are missing for the frame.
- An all-NaN column is dropped from the table of a frame, and comes back as NaN when frames are concatenated. If every frame is skipped, the column is absent ([PRE-18](Feature-Preprocessing)).
- The warning is one log line per frame and channel, with no summary at the end of the measurement.

See [Preprocessing](Feature-Preprocessing), [Measurements](Feature-Measurements).
