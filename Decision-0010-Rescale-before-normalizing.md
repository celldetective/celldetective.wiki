| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-06-25 |
| Rationale source | From commit ff85fbe4 |
| Code | `celldetective/utils/image_loaders.py` |

## Context
A segmentation model expects both a calibration and an intensity distribution. When an experiment's calibration differs from the model's, frames must be rescaled and normalized, and the order changes the percentiles computed.

## Decision
At inference `load_frames` rescales first and normalizes after, the order used by `load_image_dataset` in training.

## Rationale
`ff85fbe4` ("Stardist fixes", with the item "align training and inference stardist") and the comment in `load_frames`: "Doing it in this order keeps the intensity statistics the model was trained on consistent at inference whenever a calibration mismatch triggers rescaling."

## Alternatives
None recorded.

## Consequences
- Training and inference match, whatever the calibration.
- Spline interpolation in `zoom_multiframes` runs on raw intensities, and normalization sees its result.
- Changing this order for a new model family would break consistency with existing models.

See [Image filters and normalization](Feature-Image-filters-and-normalization), [Model training](Feature-Model-training).
