| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released in `v1.6.5`. The threshold merge was rewritten in local `dev` commits `64071952` and `b89860d7`, not pushed. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/segmentation.py`, `celldetective/processes/segment_cells.py`, `celldetective/gui/seg_model_loader.py`, `celldetective/gui/thresholds_gui.py`, `celldetective/utils/stardist_utils/__init__.py`, `celldetective/utils/cellpose_utils/__init__.py` |

## Summary
Produces one label image per frame and population, from a StarDist or Cellpose model or from a threshold pipeline built in the wizard. Models are rescaled by calibration and cell size, and experiment channels are mapped to model inputs. The [segmentation guide](https://celldetective.readthedocs.io/en/latest/segment.html) covers usage.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Both model types and thresholds have complete paths (`SegmentCellDLProcess`, `SegmentCellThresholdProcess`, `segment_frame`). Several threshold pipelines merge through `merge_instance_segmentation`, without StarDist (checked at `b89860d7`). |
| Library API | Done | `prepare_segmentation_model` and `segment_frame`, with channel, size and Cellpose overrides. |
| GUI | Done | `SegmentationModelLoader`, `ThresholdConfigWizard` and model channel selection, with `tests/gui/test_seg_model_loader.py`, `test_thresholds_gui.py` (35) and `test_model_channel_selection.py`. |
| Validation | Partial | `test_segment_frame.py` checks scale and channel logic, and `test_segmentation.py` runs models on an example image. Missing: no accuracy score on a held-out set was found in the repository. |
| Tests | Done | `test_segment_frame.py` (41), `test_stardist_padding.py`, `test_cellpose_fallback.py`. CI run 37377429896 at `a8c6139` succeeded. Not run locally. |
| User docs | Partial | `segment.rst` and how-to pages exist. Missing: `segment.rst` says "up to two" populations. |
| Changelog | Not assessed | Not traced entry by entry. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Library and GUI inference | Each other | Minor drift | `segment_frame` and `SegmentCellDLProcess.process_position` are separate. Only `segment_frame` calls `_fix_no_contrast` on uniform frames (`grep`). The effect on masks was not measured. |
| Model configuration | Experiment files | Minor drift | The channel mapping is written to `config_input.json` in the package, shared by all experiments. `use_stored_mapping` protects library callers from it. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| SEG-2 | Objects of two threshold pipelines are merged only in pairs of IoU above 0.05, one to one. An overlapping object left unpaired keeps its own label, which overwrites the earlier one where they overlap. | One cell can be cut into two labels. | Tune pipelines to avoid overlap, and correct in napari. | `merge_instance_segmentation` (`iou_matching_threshold`), `_match_instances`; checked on two squares at `b89860d7` | None |
| SEG-3 | A channel mapping saved in the GUI applies to that model in every experiment. | Reusing a model on another experiment can start from the previous mapping. | Check the mapping before submitting. | `prepare_segmentation_model` docstring | None |
| SEG-4 | No warning is raised when a model is applied to another cell type or modality than it was trained on. | Plausible masks can be systematically wrong, and every later step inherits that. | Check masks in napari, and retrain if needed. | No such check in `segment_frame`; inference about use | None |

## Resolved limitations
SEG-1 was fixed in `64071952` and `b89860d7`; the commits and the CHANGELOG describe it. The new pairing gives the masks StarDist gave, on 450 random cases compared once by hand.

| ID | Guarded by | Resolved by |
|---|---|---|
| SEG-1 | `TestMergeWithoutStarDist` | `_match_instances` |

## Remaining work
1. Compare the batch and library routes on blank frames, then align them.
2. Publish accuracy figures for shipped models, or link to where they exist.

## Related
[Image loading](Feature-Image-loading), [Image filters and normalization](Feature-Image-filters-and-normalization), [Manual correction](Feature-Manual-correction), [Model training](Feature-Model-training), [Batch processing](Feature-Batch-processing), [Tracking](Feature-Tracking)
