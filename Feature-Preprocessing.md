| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Branch only: this page describes `fix/preprocessing-integrity`, a branch on top of `dev`, pushed but not merged. Released `v1.6.5` and `dev` still have the bugs the branch fixes: truncated stacks on interruption, silent double correction, uneven wells breaking a batch, and failures that look like success. |
| Verified at | `e0d22cb` on `fix/preprocessing-integrity`, 2026-11-04 |
| Code | `celldetective/preprocessing.py`, `celldetective/utils/registration.py`, `celldetective/processes/background_correction.py`, `celldetective/gui/preprocessing_block.py`, `celldetective/gui/layouts/registration_layout.py` |

## Summary
Batch corrections applied before segmentation: background by surface fit, background without a model from other positions or frames, channel offset, and drift registration. Corrections run in the listed order and write a `Corrected_` stack beside the movie. The [preprocessing guide](https://celldetective.readthedocs.io/en/latest/preprocessing.html) covers usage.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | All four corrections read in full and run on synthetic experiments. Stacks are written through a temporary file: killed during export, a 60-frame stack stayed whole. Uneven wells run, failures stop with a message, and the fit takes a black level. Missing: a positive background close to zero can still give large values (corrected values from -206 to 39 in a synthetic frame). |
| Library API | Partial | Public functions with docstrings, in the module `docs/source/API.rst` documents. `activation_protocol` is passed on, and an invalid operation or model raises. Missing: `**kwargs` on three corrections silently accepts mistyped options, and the re-run guard is in the GUI only ([PRE-19](Feature-Preprocessing)). |
| GUI | Partial | `PreprocessingPanel.launch_preprocessing` covers the scope, the re-run popup, the empty selection and the chain, in tests on a stubbed panel that passed, and the offset of the fit in `gui/test_model_fit_layout.py`. `ProgressWindow` is stubbed in them. The real window was run once by hand with its child process, over two steps and with a cancel, on synthetic stacks. That run is not kept as a test. Missing: the position list of several wells is still built from the first well (`control_panel.py`, [PRE-17](Feature-Preprocessing)). |
| Validation | Partial | Kept in the repo: `test_paraboloid_recovers_a_known_illumination_under_cells`, `test_black_level_gives_the_true_ratio`, `test_fit_and_model_free_agree_with_the_same_black_level`, `test_flattening_recovers_a_drift_that_illumination_hides` and the recovered translation in `test_registration.py`. Registration was compared over 80 synthetic conditions and on the public `demo_adcc` movie, in one-off runs ([Decision-0012](Decision-0012-Flatten-illumination-before-registration)). Missing: the model-free correction has a ground truth only against the fit, and background corrections were not validated on real images. |
| Tests | Partial | The 97 cases of `test_preprocessing_robustness.py`, `test_background_correction_process.py`, `test_preprocessing_corrections.py`, `test_preprocessing.py` and `test_registration.py` passed at `36721ee`, where coverage was measured, covering 90 % of `preprocessing.py`, 95 % of `registration.py` and 85 % of `background_correction.py`, branches included. `gui/test_preprocessing_panel.py` (10), `gui/test_registration_roi_viewer.py` (3), `gui/test_background_model_free_layout.py` (8) and `gui/test_model_fit_layout.py` (9) passed at `e0d22cb`. At `e0d22cb`, the whole non-GUI suite gave 463 passed, with 12 failed and 6 errors only in `test_segment_frame.py` and `test_signals.py`, files this branch does not touch and which fail the same way on `dev`; `test_segmentation.py` and `test_stardist_padding.py` could not be collected here and were left out. Missing: `fix_nan` of the model-free correction is not exercised by name in these files, and no kept test runs the chain in a real window. Clearing an earlier value in a skipped frame is tested on `blank_skipped_channels` and a merge, not through `MeasurementProcess`. |
| User docs | Partial | A how-to page exists for each correction, and the registration page and settings reference cover "Flatten". Spot-checked, not audited. Missing: the re-run popup and the limitations below. The model-free guide does not mention interpolating NaNs, and the settings reference lists Offset as general although the fit has none. |
| Changelog | Done | The `Unreleased` entries on the branch match the three commits, read against the diff. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Batch window | [Batch processing](Feature-Batch-processing) | Consistent | One `ProgressWindow` for the whole list, naming the step in its status, as the process panel does ([Decision-0019](Decision-0019-One-progress-window-for-a-list-of-corrections)). |
| Output data | Experiment folder | Consistent | Stacks beside the movie, logged in `log_preprocessing.txt`. |
| Invalid values | Model-free against fit | Minor drift | Both give NaN where the background is at or below zero. A background barely above zero still gives large values in the fit. |
| Black level | Model-free against fit | Consistent | Both take the same offset with the same definition, field and default ([Decision-0017](Decision-0017-Black-level-in-the-fit)). A test checks they agree. |
| Black level | Fit against local correction | Consistent | The local correction takes the same offset, with the same definition and NaN for a background that is not positive. A test checks the ratio. |
| Interpolation | Channel offset against registration | Minor drift | Cubic for `correct_channel_offset_single_stack`, linear for `_shift_frame`. No reason recorded. |
| Log of what ran | Registration against the others | Consistent | `register_stacks` now writes its log and shifts only on export, like the other corrections. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| PRE-1 | Registration corrects translation only. | Rotation or field deformation stays in the movie, and still cells can appear to move. | Register in Fiji first. | `estimate_shift`, `_shift_frame`; `preprocessing.rst` | None |
| PRE-2 | Pixels brought in from outside the field after a shift are set to 0. | A zero band enters the image, and intensity near the frame edges can be biased. | Exclude cells near the edges. | `_shift_frame` | None |
| PRE-3 | With `reference="previous"`, shifts accumulate, including their errors. | Slow false drift over a long movie: 0.165 px RMS against 0.030 px with `first`, over 100 synthetic frames. | Use `first` if the field stays similar: on the `demo_adcc` movie it jumped by hundreds of pixels. | `estimate_drift`; synthetic run; [Decision-0014](Decision-0014-Keep-the-previous-frame-as-registration-reference) | None |
| PRE-4 | Corrected stacks are written as float32. | Files can be larger than the raw movie. | Keep enough disk space. | `_write_frames` | None |
| PRE-5 | A surface fit rests on the pixels left unmasked. | In a dense field the background can be wrong: 77 % error and 15 % of the cell signal recovered at 89 % of pixels masked, in a synthetic frame. A warning now appears above 75 % masked, and an error when too few pixels are left. | Use the model-free correction, on frames before the cells arrive. | `field_correction`; synthetic run | None |
| PRE-6 | A pixel covered in every frame of every position of a well has no model-free background. | Cells that never move, in a well with few positions, become NaN: 92 % of cell pixels with one synthetic position. Interpolating fills them, but only 72 % of the signal came back. | Use more positions, or frames before the cells arrive. | `_estimate_well_background`; synthetic run | None |
| PRE-7 | Registration cannot tell the drift of the stage from a common motion of the cells. | With no static structure, a directed migration is removed as if it were drift: a shift of -20 px for cells moving 20 px with a still stage, in a synthetic movie. | Register on a channel with static structures and read the shifts CSV. | `estimate_drift`; synthetic run | None |
| PRE-8 | Uneven illumination, fixed to the camera, competes with the sample in the correlation. | Reduced by flattening, the default, not removed: over 80 synthetic conditions, 31 are within 1 px against 17, and 49 remain further off. | Correct the background before registering, and read the shifts CSV. | `flatten_illumination`; synthetic run; [Decision-0012](Decision-0012-Flatten-illumination-before-registration) | None |
| PRE-9 | Sub-pixel shifts interpolate every frame linearly. | Noise changes with the fractional shift, from an SD of 10 to 7 at half a pixel, so texture and thresholds can vary from frame to frame. | Prefer measuring intensities over texture on registered movies. | `_shift_frame`; synthetic run | None |
| PRE-10 | The zero band of a registered movie is not excluded from a later surface fit. | The background error rises from 2.4 to 34.7 grey levels with a 30 px band, in a synthetic frame. | Put background corrections before registration. | `_non_background_mask`, `field_correction`; synthetic run | None |
| PRE-12 | A channel offset shift overshoots around sharp objects. | Intensities beyond the original range near edges: 1208 for an object peaking at 1100, in a synthetic frame. | Use whole-pixel shifts where possible. Not checked: whether whole-pixel shifts remove it on real images. | `correct_channel_offset_single_stack`; synthetic run | None |
| PRE-13 | Registering on a fluorescence channel of moving cells is unstable. | Shifts wander by hundreds of pixels with no drift present, with or without flattening, on channels 1 and 2 of the `demo_adcc` movie. Brightfield-like channels stayed around 2 px. | Register on a brightfield-like channel, and read the shifts CSV. | `estimate_drift`; run on the demo movie | None |
| PRE-14 | A static camera pattern as strong as the signal locks the drift to zero. | Dust or hot pixels make every shift come out close to 0, and flattening does not help. | Remove the pattern first. Not checked: which correction removes it best. | `estimate_drift`; synthetic run | None |
| PRE-15 | Flattening can produce very large false shifts at very low signal. | 247.69 px RMS against 13.75 px without it, on channel 2 of the demo movie at a tenth of its signal with strong illumination. | Read the shifts CSV, and set "Flatten" to 0 on such a channel. | `flatten_illumination`; run on the demo movie | None |
| PRE-16 | A cancelled correction can leave a `.tif.tmp` file in the movie folder. | Wasted disk space. No movie prefix selects it. | Delete the file. | `_write_frames`; `CHANGELOG.md` | None |
| PRE-17 | Hand-selected positions across wells of different sizes follow the first well. | Positions beyond the first well's count are dropped, with only a log warning. The other panels send first-well indices too. | Answer Yes to apply to all wells and positions. | `launch_preprocessing`, `control_panel.py`, `process_block.py`, `interactions_block.py` | None |
| PRE-18 | A measurement skips the fit correction of a frame it cannot fit. | That channel is NaN in that frame, and Haralick features of the channel are missing, or keep an earlier value if earlier measurements are not cleared. If every frame is skipped, the columns are absent. A custom measurement that returns several values and also fails on a blank channel can still stop the frame. The warning is in the log only, one line per frame. | Check the log, or use a stack corrected beforehand. Clear earlier measurements when using Haralick features. | `_apply_image_normalization`; [Decision-0016](Decision-0016-Measurements-skip-unfittable-frames) | None |
| PRE-19 | The re-run warning exists in the GUI only. | A script calling the library on a corrected stack corrects it again with no warning. | Check the movie prefix in scripts. | `already_corrected_movies`; [Decision-0013](Decision-0013-Warn-before-correcting-a-corrected-stack) | None |
| PRE-22 | A chained model-free step reads the movie of a position the first step did not process. | The background of the well comes from all its positions. If the first step changed this channel, as a division would, the movies and the processed stacks are on different scales, and the background is wrong. A warning names each such position. With an empty movie prefix, the stack read can be a `Corrected_` one from an earlier run, which the warning names. | Select the whole well, or put the model-free correction first. | `_well_background_stacks`; [Decision-0018](Decision-0018-Model-free-background-from-the-whole-well) | None |

## Resolved limitations
| ID | Limitation | Resolved by |
|---|---|---|
| PRE-11 | The fit had no black level offset, so a division kept the camera offset in the ratio. | `36721ee` on `fix/preprocessing-integrity`, not merged. See [Decision-0017](Decision-0017-Black-level-in-the-fit). |
| PRE-20 | A chained model-free step pooled only the positions selected for the run. | `cafdbab` on `fix/preprocessing-integrity`, not merged, leaving [PRE-22](Feature-Preprocessing). See [Decision-0018](Decision-0018-Model-free-background-from-the-whole-well). |
| PRE-21 | The local correction at measurement time had no black level offset. | `cafdbab` on `fix/preprocessing-integrity`, not merged. See [Decision-0017](Decision-0017-Black-level-in-the-fit). |

## Remaining work
1. Merge `fix/preprocessing-integrity`, which holds the fixes above. All its commits went through a code review pass, and those up to the fit black level through a simplify pass.
2. Handle a background barely above zero in `field_correction`.
3. Send the selection of all wells and positions from the control panel, for this panel and the others (PRE-17).
4. Add tests for `fix_nan` of the model-free correction, and keep one for the chain in a real window. Add one for clearing a skipped frame through `MeasurementProcess`.
5. Run the background corrections on real images.
6. Refuse mistyped options instead of `**kwargs`.
7. Record why the interpolation orders differ, or align them.
8. Have `documentation-writer` add the re-run popup and the limitations above to the guides.
9. Decide whether a chained model-free step reads a `Corrected_` stack of an unselected position, or only its raw movie (PRE-22). Make the top bar of the shared `ProgressWindow` say what it counts, and clear the preview between steps.
10. Speed up the flattening, about 0.8 s per 2048 px frame by default. The cheaper blurs measured were not checked for drift accuracy.
11. Replace `movie_prefix` and `source_stacks` by one way of choosing a stack: in a chained step, the logged prefix did not select it, and the log does not name the stack read.

## Related
[Experiment projects](Feature-Experiment-projects), [Image loading](Feature-Image-loading), [Segmentation](Feature-Segmentation), [Measurements](Feature-Measurements), [Decision-0012](Decision-0012-Flatten-illumination-before-registration), [Decision-0013](Decision-0013-Warn-before-correcting-a-corrected-stack), [Decision-0014](Decision-0014-Keep-the-previous-frame-as-registration-reference), [Decision-0015](Decision-0015-Chained-corrections-read-per-position), [Decision-0016](Decision-0016-Measurements-skip-unfittable-frames), [Decision-0017](Decision-0017-Black-level-in-the-fit), [Decision-0018](Decision-0018-Model-free-background-from-the-whole-well), [Decision-0019](Decision-0019-One-progress-window-for-a-list-of-corrections)
