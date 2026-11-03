| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | `filters.py` and `normalization.py` are released and unchanged since `v1.6.5`. `contrast.py` is new since `v1.6.5`, on `dev` and this branch (`42c45bd3`). |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/filters.py`, `celldetective/utils/normalization.py`, `celldetective/utils/contrast.py`, `celldetective/utils/image_cleaning.py` |

## Summary
Three kinds of intensity handling that are easy to confuse. Filters are chained by `filter_image` for the threshold wizard, spot detection, custom measurements and background activity. Normalization rescales pixels for segmentation models, in training and at inference. Display contrast only sets the sliders of viewers, annotators and napari, and never changes data.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | The filters with `filter_image`, `normalize_multichannel` and `contrast_limits` all have a path. Missing: `log_filter` ignores `blob_size`. It computes `sigma_low` and `sigma_high`, then calls `gaussian_laplace` with `sigma`, so sizes 5 and 30 gave identical output in a direct check. `dog_filter` does use it. |
| Library API | Partial | All public with docstrings. Missing: the example in `filter_image` uses `gaussian`, which raises `NameError`, and `ignore_gray_value` of `get_stack_normalization_values` is not used, as its docstring admits. |
| GUI | Partial | `FilterChoice` in `gui_utils.py` offers the filters with default arguments. Missing: see FLT-4. The `log_filter` entry shows a `blob_size` of 30 that has no effect. |
| Validation | Partial | `tests/test_contrast.py` checks contrast against constructed images. Filters wrap `scipy` and `scikit-image`. Missing: from test names, filter tests check type, shape and argument handling rather than the result, which would have caught `log_filter`. Test bodies were not all read. |
| Tests | Partial | `test_filters.py`, `test_filters_arguments.py`, `test_contrast.py` and `test_contrast_limits.py` exist, with none among the failures named in CI run 39114832778 at `59bc7c5`. Not run locally. Missing: see Validation. No test file is named after `normalization.py`; indirect coverage was not traced. |
| User docs | Partial | `segment.rst` names the filters and the training guide covers normalization. Missing: `grep` over `reference/` finds no table of filters and their arguments. |
| Changelog | Partial | The `[Unreleased]` contrast entry matches `contrast.py`. Missing: entries on filters were not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Training and inference | Segmentation | Consistent | Both use `normalize_multichannel` (`train_segmentation_model.py`, `segmentation.py`), rescaling first. See [Decision 0010](Decision-0010-Rescale-before-normalizing). |
| One normalization routine | `normalize_multichannel` | Minor drift | `normalize_per_channel` does a similar job with a default of 0.1 rather than 0.0, and `grep` finds no caller in the package. |
| Display contrast | Viewers, annotators, napari | Consistent | All call `contrast.py`. `42c45bd3` replaced 1-99.99th and 1-99.9th percentile variants. |
| Filter names | Configuration, window | Minor drift | Instruction files store `gauss`, and the window lists `gauss_filter`. `sauvola` exists in `filters.py`, but is commented out of the window. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| FLT-1 | Filter names in instruction files are passed to Python's `eval` by `filter_image`. | A misspelled name stops the run with a bare `NameError`. An instruction file received from someone else is treated as code, so it needs the trust given to a script. | Use instruction files from known sources, and pick filters in the window. | `filter_image`, `func = eval(f[0] + "_filter")` | None |
| FLT-2 | Each frame and channel is normalized on its own percentiles by default. | Brightness differences between frames or wells are removed from what a model sees. Suspected: a frame with no cells has its noise stretched to the full range, which could produce false detections. Measurements are not affected, as they read raw pixels (`_load_frames_to_measure`). | Fixed values instead of percentiles, where the model allows it. | `load_frames`, `normalize_multichannel` | None |
| FLT-3 | Pixels equal to 0 are treated as no data: left out of the percentiles and kept at 0, while other low values can go negative. | After background subtraction or registration, zeros are no longer the darkest pixels of the normalized image. | None for users. | `normalize`, `ignore_gray_value=0.0` | None |
| FLT-4 | The filter window lays out two argument fields. The third argument of `local_filter` (offset) is hidden, and its `method` field only accepts numbers. Suspected: arguments of a previously selected filter stay in the disabled fields and are sent along. | Local thresholding is stuck on `mean` with offset 0 from the window. | Edit the instructions file. | `FilterChoice.update_arguments`, `add_current_feature`; read, not run | None |

## Remaining work
1. Make `log_filter` use `blob_size`, and check its effect on saved threshold configurations that rely on today's behaviour.
2. Replace `eval` with a lookup among the known filters, with a clear error for an unknown name.
3. Show all arguments in `FilterChoice`, and clear stale values when the filter changes.
4. Test filter results against expected values, and add a direct test of `normalize_multichannel`.
5. Remove `normalize_per_channel` if nothing outside the package uses it.

## Related
[Image loading](Feature-Image-loading), [Segmentation](Feature-Segmentation), [Measurements](Feature-Measurements), [Preprocessing](Feature-Preprocessing), [Model training](Feature-Model-training)
