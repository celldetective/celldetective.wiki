| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released: `segmentation.py`, `segment_cells.py`, `seg_model_loader.py` and `thresholds_gui.py` are unchanged since `v1.6.5`, on `dev` and on this branch. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/segmentation.py`, `celldetective/processes/segment_cells.py`, `celldetective/gui/seg_model_loader.py`, `celldetective/gui/thresholds_gui.py`, `celldetective/utils/stardist_utils/__init__.py`, `celldetective/utils/cellpose_utils/__init__.py` |

## Summary
Produces one label image per frame and population, from a StarDist or Cellpose model or from a threshold pipeline built in the wizard. Models are rescaled by calibration and cell size, and experiment channels are mapped to model inputs. The [segmentation guide](https://celldetective.readthedocs.io/en/latest/segment.html) covers usage.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Both model types and thresholds have complete paths (`SegmentCellDLProcess`, `SegmentCellThresholdProcess`, `segment_frame`). Missing: `merge_instance_segmentation` calls `matching` with a fixed `thresh=0.5`, so its `iou_matching_threshold=0.05` default has no effect below 0.5. |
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
| SEG-1 | Merging several threshold pipelines needs StarDist. Without it, only the first pipeline's mask is kept, with a log warning. | On a base install, objects from the other pipelines are missing from the masks. | Install `[all]`, or use one pipeline. | `merge_instance_segmentation` | None |
| SEG-2 | Objects from two threshold pipelines overlapping with an IoU under 0.5 are not merged, and the later label overwrites the earlier one where they overlap. | One cell can be cut into two labels. | Tune pipelines to avoid overlap, and correct in napari. | `merge_instance_segmentation` | None |
| SEG-3 | A channel mapping saved in the GUI applies to that model in every experiment. | Reusing a model on another experiment can start from the previous mapping. | Check the mapping before submitting. | `prepare_segmentation_model` docstring | None |
| SEG-4 | No warning is raised when a model is applied to another cell type or modality than it was trained on. | Plausible masks can be systematically wrong, and every later step inherits that. | Check masks in napari, and retrain if needed. | No such check in `segment_frame`; inference about use | None |

## Remaining work
1. Make the merge threshold effective, or remove the parameter.
2. Compare the batch and library routes on blank frames, then align them.
3. Publish accuracy figures for shipped models, or link to where they exist.

## Related
[Image loading](Feature-Image-loading), [Image filters and normalization](Feature-Image-filters-and-normalization), [Manual correction](Feature-Manual-correction), [Model training](Feature-Model-training), [Batch processing](Feature-Batch-processing), [Tracking](Feature-Tracking)
