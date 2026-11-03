| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Not assessed |
| Availability | Released: training processes, settings windows and `downloaders.py` are unchanged since `v1.6.5`, on `dev` and on this branch. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/processes/train_segmentation_model.py`, `celldetective/processes/train_signal_model.py`, `celldetective/gui/settings/_settings_segmentation_model_training.py`, `celldetective/gui/settings/_settings_event_model_training.py`, `celldetective/utils/downloaders.py` |

## Summary
Trains or transfers StarDist, Cellpose and event detection models from the GUI, and downloads models and datasets from Zenodo into the package's `models` and `datasets` folders. Apart from placeholders and tracking configurations, models are not in the repository. Guides cover [segmentation training](https://celldetective.readthedocs.io/en/latest/how-to-guides/advanced/train-a-segmentation-model-from-scratch.html) and [event model training](https://celldetective.readthedocs.io/en/latest/how-to-guides/advanced/train-an-event-detection-model.html).

**This page is partly an outline.** The training code was read in part, and no model was trained for it.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Not assessed | `TrainSegModelProcess.run` branches to `train_stardist_model` and `train_cellpose_model`; `TrainSignalModelProcess` located. Branches not followed to the end. |
| Library API | Partial | `train_segmentation_model` and `train_signal_model` launch `scripts/` from a JSON configuration. `SignalDetectionModel` is usable directly. Missing: no equivalent direct class for segmentation training was found. |
| GUI | Not assessed | Settings windows have finish, error and cancel handlers (`on_training_finished`, `on_training_error`, `on_training_cancel`). Not driven. |
| Validation | Not assessed | Validation splits and held-out scores were not traced. |
| Tests | Partial | `test_signals.py` trains an event model. `test_stardist_padding.py`, `test_downloaders.py` (11), `gui/test_downloader_thread_safety.py`. CI run 37377429896 at `a8c6139` succeeded. Not run locally. Missing: no test found that runs `TrainSegModelProcess` to completion. |
| User docs | Not assessed | Four how-to pages exist. Claims not checked. |
| Changelog | Not assessed | The `1.6.5` download fix matches `_name_weights_after_model` and its tests. The rest was not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Sibling comparison | The two training routes | Not assessed | Not compared. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| TRN-1 | Models and datasets are stored in the installed package folder. | They belong to an environment rather than a project. What an upgrade or a new environment keeps was not tested. | Keep a copy of trained models. | `locate_segmentation_model`, paths in `test.yml` | None |
| TRN-2 | Training an event model on long annotated signals cuts them to the first window, and events past it become "no event". | Late events teach the model that nothing happens. | Set a model length that covers the movie. | `truncate_training_signals` | None |
| TRN-3 | First use of a model needs Zenodo. | Offline machines cannot download it, and comments in `test.yml` record frequent 5xx answers. | Download in advance. | `downloaders.py`, `test.yml` | None |
| TRN-4 | StarDist training has fixed settings in the code: 32 rays, grid (2, 2), patches of 256 by 256. | These cannot be changed in the window. | Train from Python with StarDist directly. | `train_stardist_model` | None |

## Remaining work
1. Complete this assessment by reading both training routes and training on the shipped datasets.
2. State what happens to trained models on upgrade, and test it.

## Related
[Decision 0006](Decision-0006-Models-in-the-package-folder), [Demos and datasets](Feature-Demos-and-datasets), [Segmentation](Feature-Segmentation), [Event detection](Feature-Event-detection), [Manual correction](Feature-Manual-correction), [Packaging and installation](Feature-Packaging-and-installation)
