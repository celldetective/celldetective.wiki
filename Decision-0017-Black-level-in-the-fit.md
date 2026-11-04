| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-04 |
| Rationale source | Mixed |
| Code | `celldetective/preprocessing.py` (`field_correction`), `celldetective/gui/layouts/model_fit_layout.py`, `celldetective/gui/gui_utils.py` (`CameraOffsetLineEdit`) |

## Context
The model-free correction takes a camera black level, and the fit did not. A division by the fit kept the offset in the ratio, so divided intensities were biased and not comparable between the two corrections ([PRE-11](Feature-Preprocessing)).

## Decision
The fit and the local correction take the same offset as the model-free correction, with the same definition: a division gives `(image - offset) / (background - offset)`, and a subtraction is unchanged. It has the same field in the interface, 0 by default, and is logged the same way on stacks. A fit correction at measurement time takes it too.

## Rationale
From the maintainer: add the black level to the fit, and to the local correction too. Lining up with the model-free definition, rather than giving the fit its own, is an implementation choice: it is what makes their results comparable. In tests, the corrected ratio matches the true ratio within 2 %, and the two corrections agree within 3 % at the peak of a cell on the same synthetic experiment.

The surface is fitted on the raw frame and the offset taken off afterwards, so the mask and the fit do not depend on it.

## Alternatives
Taking the offset off the frame before the fit: not chosen, for the reason above. It was not compared.

## Consequences
- The default of 0 leaves existing results unchanged.
- The field is grayed out, and reads as no offset, unless the operation is a division, as the maintainer asked: a subtraction cancels the offset. The exception is a model-free subtraction optimized for each frame, where it does not cancel, and which the maintainer kept available. A test covers this case.
- An offset at or above the background gives NaN, with the existing warning.
- The offset applies to raw camera values. As with the model-free correction, nothing stops it being applied to a stack an earlier step already divided.
- A local division by a background that is not positive now gives NaN, as the other corrections do, rather than negative or infinite values.

See [Preprocessing](Feature-Preprocessing).
