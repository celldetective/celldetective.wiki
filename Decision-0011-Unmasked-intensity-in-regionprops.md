| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2025-01-26 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/regionprops/_regionprops.py` |

The date is the commit introducing the module (`9ce4a063`). Its message names only channel selection; the unmasked crop is in that commit (`image_intensity`).

## Context
Custom measurements receive the cell's bounding box as `intensity_image`. In scikit-image, `image_intensity` multiplies that crop by the cell mask, so a custom function never sees the real pixels outside the cell, and sees zeros in their place. That cannot be changed from outside: `image_intensity` is a property of `RegionProperties`, and every custom function receives its result.

## Decision
`CustomRegionProps` subclasses `RegionProperties` and overrides `image_intensity` to return the raw crop. Custom functions get the mask separately as `regionmask`, and apply it themselves. All measurements run through `celldetective.regionprops`, apart from the threshold window described below.

## Rationale
From the maintainer: custom measurements needed to remeasure an image crop without masking out the actually detected mask, and that needed a modification at the core of regionprops.

`reference/regionprops.rst` gives a case: a threshold-based measurement such as `area_dark_intensity` classifies pixels by their real intensity distribution. With zeros in place of the background, those pixels would count as dark.

Channel names (`channel_names`, `target_channel`) came in the same commit and use the same subclass, but they are not the reason for the unmasked crop.

## Alternatives
None recorded.

## Consequences
- Custom measurements can use real pixels around the cell.
- A custom function that forgets `regionmask` silently includes pixels outside the cell. The docs warn about this, and nothing enforces it.
- An unintended side effect, confirmed as a bug by the maintainer: weighted centroid and moment properties lost their mask, see [MEA-5](Feature-Measurements). The decision covers custom measurements only, and does not extend to these properties. The mean, maximum, minimum and standard deviation gave the same values as scikit-image, because they select mask pixels themselves.
- The module imports private names from `skimage.measure._regionprops`, and `requirements.txt` does not pin `scikit-image`, so a new release could break it.
- `thresholds_gui.py` calls scikit-image's `regionprops_table` directly, so the statement of `reference/regionprops.rst` that the custom version is used "for all single-cell measurements" does not hold there.

See [Measurements](Feature-Measurements).
