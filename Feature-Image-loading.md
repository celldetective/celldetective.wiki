| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Divergent |
| Availability | Released. `utils/image_loaders.py` is unchanged on `dev` since `v1.6.5`, with 16 changed lines on this branch from `e935e059`. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/utils/image_loaders.py` |

## Summary
Every step reads movies through this module. `locate_stack` and `locate_stack_lazy` return a whole movie as `(T, Y, X, C)` using the axes in the TIFF metadata, and `load_frames` returns chosen images by page index, for the segmentation, measurement and preprocessing loops. File types and dimensions are listed in the [file formats reference](https://celldetective.readthedocs.io/en/latest/reference/file-formats.html).

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | ImageJ, OME-TIFF and Fiji hyperstacks over 4 GB have a path (`_load_stack_from_series`, `_read_pages_from_memmap`). Missing: `load_frames` gets wrong images from a movie stored channel by channel, see IMG-1. |
| Library API | Partial | `locate_stack`, `locate_stack_lazy`, `locate_labels`, `load_frames` and `auto_load_number_of_frames` are importable, with docstrings. Missing: the `dtype` argument of `load_frames` is accepted and ignored (`return frames  # .astype(dtype)`), while its docstring example asks for `uint8`. |
| GUI | N/A | No window of its own. Channels and the movie prefix are set in [Experiment projects](Feature-Experiment-projects). |
| Validation | N/A | No scientific estimate. Whether the right pixels arrive is covered under Tests. |
| Tests | Partial | `tests/test_image_formats.py` covers XY, CXY, TXY, PXY, TCXY, PCXY, OME-TIFF and the single-page hyperstack. `tests/gui/test_stack_visualizer_formats.py` covers the viewer. CI run 39114832778 at `59bc7c5` reports no failure in `test_image_formats.py` on Full 3.11; the GUI file did not run there. Not run locally. Missing: no test calls `locate_stack_lazy` directly, and none uses a channel-first movie. |
| User docs | Partial | `reference/file-formats.rst` matches the Z-stack behaviour. Missing: it does not state the required page order, and says Micro-Manager stacks are "deinterlaced automatically", for which `grep` finds no code. |
| Changelog | Done | The `1.6.5` entry on hyperstacks over 4 GB matches `_read_pages_from_memmap` and `d5adb2a1`. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Order of channels and frames | `locate_stack` against `load_frames` | Divergent | The first follows the metadata axes. The second reads page numbers from `_get_img_num_per_channel`, which assumes channels interleaved within each time point. See IMG-1. |
| Eager and lazy loading | `locate_stack`, `locate_stack_lazy` | Consistent | Both use `_reshape_series_to_tyxc`. |
| Errors | Rest of the module | Minor drift | `locate_stack` raises `FileNotFoundError`, `locate_stack_lazy` returns `None` so that the caller falls back, and `load_frames` logs and returns `None`. `_load_frames_to_segment` passes that `None` on to `interpolate_nan_multichannel` without a check. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| IMG-1 | The analysis loops assume pages ordered time, then channel. A movie stored channel by channel is read wrongly with no error, while viewers using the metadata show it correctly. | Segmentation and measurements can use the wrong channel or frame while the movie looks right on screen. A 4-frame, 2-channel OME-TIFF with axes `CTYX` (tifffile 2023.4.12): `locate_stack` gives the values of frame 1 as 11 and 12, `load_frames` gives 21 and 31. Which microscope exports use this order was not checked. | Check that a frame loaded for analysis matches the viewer. Re-save with time before channel. | `_get_img_num_per_channel`, `load_frames`; reproduced on a synthetic file, full pipeline not run | None |
| IMG-2 | A movie with both Z and time is flattened into one long time axis, with no warning. | A `TZYX` movie of 3 times 4 slices becomes 12 frames, so tracks and time values mean nothing. The docs say this data is unsupported, but the software accepts it. | Project or split before import. | `_reshape_series_to_tyxc`, `TZYX` gives `(12, 8, 8, 1)` | None |
| IMG-3 | With no time axis in the metadata, more than 5 channels are taken for time. | A 6-channel single image is read as 6 frames of one channel. | Keep to 5 channels or fewer in such a file. | `_reshape_series_to_tyxc`, `CYX` with 6 channels gives `(6, 8, 8, 1)` | None |
| IMG-4 | TIFF only, and one movie per position. If several files match the prefix, the first one `glob` returns is used. | Other formats must be converted first. Two matching files in a `movie` folder leave the choice to the file system. | Keep one movie per prefix. | `locate_stack`, `stack_path[0]` | None |
| IMG-5 | Lazy reading works only for uncompressed, contiguously stored TIFFs. | A compressed movie is loaded whole into memory when opened in napari. | Save uncompressed. | `locate_stack_lazy`, returns `None` for these files | None |

## Remaining work
1. Read frames in the order the metadata gives, or refuse a page order the loops cannot handle, and add a channel-first test. This closes IMG-1.
2. Warn when Z and time are merged (IMG-2) and when channels are taken for time (IMG-3).
3. Remove the `dtype` argument of `load_frames`, or apply it.
4. Correct the Micro-Manager statement in `file-formats.rst`, through `documentation-writer`, once someone checks a real Micro-Manager file.

## Related
[Decision 0009](Decision-0009-Frames-returned-as-on-disk), [Decision 0010](Decision-0010-Rescale-before-normalizing), [Experiment projects](Feature-Experiment-projects), [Image filters and normalization](Feature-Image-filters-and-normalization), [Segmentation](Feature-Segmentation), [Measurements](Feature-Measurements)
