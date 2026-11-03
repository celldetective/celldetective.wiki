| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Not assessed |
| Availability | Released: `napari/utils.py` and `frame_segmentation.py` are unchanged since `v1.6.5`. `threshold_segmentation.py` differs slightly on this branch. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/napari/utils.py`, `celldetective/napari/frame_segmentation.py`, `celldetective/napari/threshold_segmentation.py` |

## Summary
napari viewers to correct masks and tracks and to prepare training annotations, with side panels that segment the displayed frame by model or threshold.

**This page is an outline** from function names, tests and docstrings. The viewers were not opened, and the code was only partly read, so most ratings stay `Not assessed`.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Not assessed | `control_segmentation_napari`, `control_tracks`, `correct_annotation` and `launch_segmentation_viewer` located. Branches not followed. |
| Library API | Partial | Functions are importable but drive a napari session. Missing: only helpers such as `merge_labels` and `combine_labels` work without a viewer. |
| GUI | Not assessed | Reached from the process panel through `NapariLoaderThread`. Not driven. |
| Validation | N/A | Edits are made by the user, and no estimate is produced. |
| Tests | Done | `test_frame_segmentation_panel.py` (37), `test_threshold_segmentation_panel.py` (38), `test_annotation_frame_segmentation.py` (11), `test_layer_controls_access.py` (4). CI run 37377429896 at `a8c6139` succeeded. Not run locally. |
| User docs | Not assessed | `annotate-for-segmentation.rst` and `correct-a-track.rst` exist. Claims not checked. |
| Changelog | Not assessed | Not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Sibling comparison | Stack viewers | Not assessed | Not compared. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| COR-1 | Tied to `napari<0.6.0`. | A napari upgrade may need porting work. | Keep the pin. | `requirements.txt`; `_layer_controls` in `napari/utils.py` | None |

## Remaining work
1. Complete this assessment by reading the export paths and using a viewer on the demo.

## Related
[Segmentation](Feature-Segmentation), [Tracking](Feature-Tracking), [Model training](Feature-Model-training)
