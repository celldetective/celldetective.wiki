| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released: `measure.py`, `extra_properties.py` and `measure_cells.py` are unchanged since `v1.6.5`. `_settings_measurements.py` differs on `dev` and on this branch. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/measure.py`, `celldetective/regionprops/_regionprops.py`, `celldetective/extra_properties.py`, `celldetective/processes/measure_cells.py`, `celldetective/gui/settings/_settings_measurements.py` |

## Summary
Adds per-frame columns to the tracking table, or to a table without tracks: shape and intensity from the mask, intensity at a distance from the edge, in circles or rings around a position, Haralick texture, spots, and custom functions in `extra_properties.py`. Background can be corrected per cell or by surface fit. The [measurement guide](https://celldetective.readthedocs.io/en/latest/measure.html) covers usage.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | `MeasurementProcess.parallel_job` calls `measure_features` and `measure_isotropic_intensity`, tracked or not (`check_possible_measurements`). Custom function signatures are documented at the top of `extra_properties.py`. Read, not run. Missing from this check: the branches inside `measure_features`, spot detection and the corrections were not followed. Missing: weighted centroid and moment properties are wrong, see MEA-5. |
| Library API | Done | `measure`, `measure_features`, `compute_haralick_features`, `measure_isotropic_intensity`. |
| GUI | Partial | `SettingsMeasurements` with its viewers. `tests/gui/test_measurement_settings.py` (27), `test_extra_properties_new_gui.py` (12). Missing: many of these tests call `pytest.skip` when a window is unavailable, and whether they skip in CI was not checked. |
| Validation | Partial | `test_measure.py` checks areas and intensities on drawn shapes, and `test_extra_properties_new.py` (29) the custom functions. Missing: Haralick values and spot counts were not seen compared with an accepted implementation. |
| Tests | Done | Those files, plus `test_contact_site_intensity.py` and `test_measure_untracked_isotropic.py`. CI run 37377429896 at `a8c6139` succeeded. Not run locally. |
| User docs | Done | `measure.rst`, `reference/measurements.rst`, `write-a-custom-measurement.rst`. Table behaviour matches; the rest was not audited. |
| Changelog | Not assessed | Not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Library and GUI loops | Each other | Minor drift | `measure` and `MeasurementProcess.parallel_job` keep separate frame loops, around the same measuring functions. |
| Identity column | Tracked tables | Minor drift | Untracked tables use `ID` rather than `TRACK_ID`, as `measure.rst` states. Downstream code handles it through `extract_identity_col`. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| MEA-1 | Intensities are in image units, and nothing normalises them across wells or days. | A difference in absolute intensity between conditions can reflect acquisition rather than biology. | Correct background, keep settings the same, and normalise deliberately. | `measure_features`; no global normalisation seen | None |
| MEA-2 | Isotropic intensity is centred on the position and ignores cell shape. | For a spread or elongated cell, a circle mixes cell and background, and neighbours can enter the ring. | Use mask-based or edge-distance measurements. | `measure_isotropic_intensity` | None |
| MEA-3 | Haralick texture depends on normalisation percentiles, grey levels and distance. | Values are comparable only with identical settings. | Keep one configuration across an experiment. | `compute_haralick_features` signature | None |
| MEA-4 | Mask measurements inherit segmentation errors. | A merged mask averages two cells, without warning. | Correct masks first. | `parallel_job`; inference about use | None |
| MEA-5 | Bug, confirmed by the maintainer, with a fix proposed in PR #42 (not merged): weighted centroid and moment properties include pixels outside the cell, a side effect of the unmasked crop ([Decision 0011](Decision-0011-Unmasked-intensity-in-regionprops)). | `centroid_weighted` and `moments_weighted` differ from scikit-image: on an L-shaped cell with a bright neighbour inside its bounding box (scikit-image 0.24.0), `centroid_weighted-0` is 3.58 against 7.13. These two are not in the window's list, so this concerns instruction files, Python use and custom functions that forget `regionmask`. | Apply `regionmask` in custom functions, and do not read the weighted properties as cell-only until this is fixed. | `CustomRegionProps.image_intensity`; compared on a synthetic image | None |

## Remaining work
1. Merge [PR #42](https://github.com/celldetective/celldetective/pull/42) into `dev`, which fixes [MEA-5](Feature-Measurements), then move the limitation to Resolved limitations with its commit.
2. Check Haralick output against an accepted implementation.
3. Report how many GUI tests skip in CI, since skips can hide coverage here.

## Related
[Decision 0011](Decision-0011-Unmasked-intensity-in-regionprops), [Table schema](Feature-Table-schema), [Image loading](Feature-Image-loading), [Tracking](Feature-Tracking), [Event detection](Feature-Event-detection), [Neighborhoods and pairs](Feature-Neighborhoods-and-pairs), [Table explorer](Feature-Table-explorer)
