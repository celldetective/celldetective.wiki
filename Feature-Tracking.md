| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released: `track_cells.py` and `_settings_tracking.py` are unchanged since `v1.6.5`. `tracking.py` has a 7-line fix on `dev` (`660d6ce`) that this branch lacks. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/tracking.py`, `celldetective/processes/track_cells.py`, `celldetective/gui/settings/_settings_tracking.py` |

## Summary
Links masks across frames into `output/tables/trajectories_<population>.csv`, with bTrack by default or trackpy, then filters, interpolates and extrapolates tracks. It also classifies each track by its first detection. The [tracking guide](https://celldetective.readthedocs.io/en/latest/track.html) covers usage.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | `track`, `clean_trajectories` and `TrackingProcess.process_position` read. Missing: with trackpy and no search range, `track` logs and returns `None`, which the process then fails to unpack. The window fills the field with 30 by default, so this takes a cleared field or a hand-written configuration. |
| Library API | Done | `track` takes `objects`, `configuration` and `clean_trajectories_kwargs`; its helpers are public with docstrings. |
| GUI | Done | `SettingsTracking` with tracker choice and post-processing. `tests/gui/test_settings_tracking.py` (12). |
| Validation | Partial | `test_tracking.py` checks post-processing arithmetic on small tables. Missing: no score of tracking accuracy against known identities was found, although the simulator records them. |
| Tests | Partial | `test_tracking.py` (16), `test_tracking_image_shape.py`. CI run 37377429896 at `a8c6139` succeeded. Not run locally. Missing: no test names `TrackingProcess`; GUI routes not traced. |
| User docs | Partial | The table name and post-processing in `track.rst` match. Missing: it advertises lineage analysis, but no analysis window using lineage was found (TRK-1). |
| Changelog | Not assessed | Not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Output columns | bTrack and trackpy | Minor drift | `_run_trackpy_tracking` fills `generation`, `root` and `parent` with constants, so the columns exist but carry no lineage. |
| Calibrated positions | bTrack and trackpy | Minor drift | `track` writes `POSITION_X_um` and `POSITION_Y_um` only in the bTrack branch. |
| Output table | Measurements | Consistent | Same table, extended by the measurement step. See [Decision 0003](Decision-0003-Per-position-CSV-tables). |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| TRK-1 | Lineage columns are written, but in the code searched they are only excluded from feature lists. | A dividing cell's daughters are analysed as separate tracks. | Use the columns from Python. | `gui/hazard_ui.py` `_NOT_FEATURES`, `annotator_common.py`, `data_cleaning.py`; search by column name | None |
| TRK-2 | A track first seen within a fixed 20 px of the edge is marked as such, whatever the magnification. | At other scales, cells can be wrongly counted as entering the field or not, which changes who counts as left-censored. | Review `class_firstdetection`. | `write_first_detection_class`, `edge_threshold=20` | None |
| TRK-3 | Tracking errors are not flagged. A swap between two close cells yields two plausible tracks. | In crowded movies, event times and contact histories can be attached to the wrong cell, with no warning. | Inspect tracks in napari, and tune the tracker. | No confidence output in `track`; inference about use | None |
| TRK-4 | Interpolated and extrapolated rows have a position but no mask. | Frames without a real detection count as observations of the cell. | Filter on `class_id`. | `track.rst`; `clean_trajectories` | None |
| TRK-5 | trackpy tables have no `POSITION_X_um` or `POSITION_Y_um` columns. | Positions in µm are missing from the table when trackpy is chosen. | Multiply the pixel columns by the calibration in the Table explorer. | `track`, columns written only when `btrack_option` is true | None |

## Remaining work
1. Bring in `660d6ce` from `dev`.
2. Report a missing trackpy search range clearly in the progress window.
3. Score tracking on the simulator's identities.
4. Decide on lineage: analyse it, or stop advertising it.
5. Write the calibrated columns for trackpy.
6. Decide on the [default tracker](Concept-Default-tracker).

## Related
[Decision 0005](Decision-0005-bTrack-as-the-default-tracker), [Default tracker](Concept-Default-tracker), [Segmentation](Feature-Segmentation), [Measurements](Feature-Measurements), [Manual correction](Feature-Manual-correction), [Synthetic experiments](Feature-Synthetic-experiments)
