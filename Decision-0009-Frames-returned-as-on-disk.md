| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-09-19 |
| Rationale source | From commit 9ace31fb |
| Code | `celldetective/utils/image_loaders.py`, `celldetective/utils/image_cleaning.py` |

The date is that of the merge bringing the current comment (`9ace31fb`, PR #37). No earlier discussion was searched.

## Context
Segmentation models and contrast sliders cannot handle a uniform frame, so `_fix_no_contrast` adds a value to one pixel. Applied in a shared loader, this would reach every consumer.

## Decision
`load_frames` returns the pixels as they are on disk. A consumer that cannot handle a uniform frame applies `_fix_no_contrast` itself.

## Rationale
From the comment in `load_frames`: "Consumers that cannot handle a uniform frame (segmentation models, contrast sliders) guard for it themselves; faking contrast here would leak into exported movies, measurements and blank-frame checks."

## Alternatives
Applying the guard inside the loader, which the comment rules out. No other alternative recorded.

## Consequences
- Measurements and exported movies are not altered.
- Each consumer must remember the guard. `segment_frame` applies it and `SegmentCellDLProcess` does not, see [Batch processing](Feature-Batch-processing).

See [Image loading](Feature-Image-loading).
