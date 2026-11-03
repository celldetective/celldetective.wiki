| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released: `preprocessing.py`, `utils/registration.py`, `background_correction.py` and `preprocessing_block.py` are unchanged since `v1.6.5`, on `dev` and on this branch. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/preprocessing.py`, `celldetective/utils/registration.py`, `celldetective/processes/background_correction.py`, `celldetective/gui/preprocessing_block.py` |

## Summary
Batch corrections applied before segmentation: background by surface fit, background without a model from other positions or frames, channel offset, and drift registration. Corrections run in the listed order and write a `Corrected_` stack beside the movie. The [preprocessing guide](https://celldetective.readthedocs.io/en/latest/preprocessing.html) covers usage.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Registration and `_write_frames` read in detail: frames are written one at a time, through a temporary file when overwriting. Not run. Missing from this check: the branches of `correct_background_model`, `correct_background_model_free` and `correct_channel_offset` were not followed, so they rest on their tests. |
| Library API | Done | Public functions with docstrings, in the module `docs/source/API.rst` documents. |
| GUI | Done | `PreprocessingPanel.launch_preprocessing` asks for the scope, chains protocols through `Corrected` and stops the chain on cancel. |
| Validation | Partial | `tests/test_registration.py` recovers a known translation, and `test_coefficient_is_the_exact_l1_optimum` checks the coefficient. Missing: no comparison of corrected intensities with a ground truth was found. |
| Tests | Done | `test_registration.py` (13), `test_preprocessing_corrections.py` (12), `test_preprocessing.py` (4), `gui/test_background_model_free_layout.py` (7). CI run 37377429896 at `a8c6139` succeeded. Not run locally. |
| User docs | Done | A how-to page exists for each correction. The `Corrected_` prefix and order match the code. Spot-checked, not audited. |
| Changelog | Done | The `1.6.5` entries on chained corrections and the log match the chain and `_log_preprocessing_step`. Spot-checked. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Batch window | [Batch processing](Feature-Batch-processing) | Minor drift | One `ProgressWindow` per correction in the list, with `position_info=False`, against one window for the process panel. |
| Output data | Experiment folder | Consistent | Stacks beside the movie, logged in `log_preprocessing.txt`. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| PRE-1 | Registration corrects translation only. | Rotation or field deformation stays in the movie, and still cells can appear to move. | Register in Fiji first. | `estimate_shift`, `_shift_frame`; `preprocessing.rst` | None |
| PRE-2 | Pixels brought in from outside the field after a shift are set to 0. | A zero band enters the image, and intensity near the frame edges can be biased. | Exclude cells near the edges. | `_shift_frame` | None |
| PRE-3 | With `reference="previous"`, shifts accumulate, including their errors. | Possible slow false drift over a long movie. | Use `first` if the field stays similar. | `estimate_drift` docstring | None |
| PRE-4 | Corrected stacks are written as float32. | Files can be larger than the raw movie. | Keep enough disk space. | `_write_frames` | None |

## Remaining work
1. Add a ground truth check of background correction on simulated cells.
2. Decide whether a list of corrections shares one progress window.

## Related
[Experiment projects](Feature-Experiment-projects), [Image loading](Feature-Image-loading), [Segmentation](Feature-Segmentation), [Measurements](Feature-Measurements)
