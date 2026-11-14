| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Consistent |
| Availability | On `dev`: [PR #45](https://github.com/celldetective/celldetective/pull/45) (`fix: image loading limitations IMG-1 to IMG-10`) was squash-merged as `570a7b37` on 2026-11-11. Not released yet: `v1.6.5` still has the old behaviour, with IMG-1 to IMG-9 open. |
| Verified at | `14cececc` on `dev`, 2026-11-14 |
| Code | `celldetective/utils/image_loaders.py`, `celldetective/utils/experiment.py` |

## Summary
Every step reads movies through this module:
- `locate_stack` and `locate_stack_lazy` return a whole movie as `(T, Y, X, C)`: napari and the viewer.
- `auto_load_number_of_frames` counts its frames.
- `load_frames` returns chosen images for the segmentation, measurement, tracking and preprocessing loops and the Qt viewers.

File types and dimensions are listed in the [file formats reference](https://celldetective.readthedocs.io/en/latest/reference/file-formats.html).

On `dev`, all of these follow one page plan per file ([Decision-0038](Decision-0038-One-page-plan-for-every-reader)). The plan is built from the tifffile series and maps each image number of the loops (`t * n_channels + c`) to the file and page that hold it. The ratings below describe `dev`. In `v1.6.5`, the loops assume pages ordered time, then channel, in one file, and disagree with napari wherever that is not true (the resolved limitations below).

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Read correctly by all four readers: ImageJ and OME-TIFF in any axis order, Bio-Formats files (`XYZCT`, `XYCZT`, `XYZTC`, multi-file sets, also under a Windows short path such as `RUNNER~1`, through `_path_key`), Z with time ([Decision-0039](Decision-0039-Z-with-time-is-projected)), RGB time-lapses, plain stacks, Micro-Manager MMStack and NDTiff, and hyperstacks over 4 GB. Missing: only the first position of a multi-position file (IMG-10), and only the first index of other axes (IMG-11). |
| Library API | Partial | `locate_stack`, `locate_stack_lazy`, `locate_labels`, `load_frames` and `auto_load_number_of_frames` are importable, with docstrings. Missing: the `dtype` argument of `load_frames` is still accepted and ignored (`return frames  # .astype(dtype)`), while its docstring example asks for `uint8`. `auto_load_number_of_frames` returns `None` for a file with no usable series (IMG-12). |
| GUI | N/A | No window of its own. Channels and the movie prefix are set in [Experiment projects](Feature-Experiment-projects). The channel count there also decides how a channel axis without time is read ([Decision-0040](Decision-0040-The-experiment-decides-channels-or-frames)). |
| Validation | N/A | No scientific estimate. Whether the right pixels arrive is covered under Tests. |
| Tests | Partial | CI (`unitary tests`, Linux and Windows, Python 3.9 to 3.11) passed on the merge `570a7b37` and on `14cececc`. All 16 tests of `tests/test_image_loading_limitations.py` passed locally at `31adf5cf`. `tests/test_image_loading_regressions.py` adds `TestReadersAgreeAfterFixes`, which checks that eager, lazy, frame count and loops give the same pixels on each fixed layout, an unparseable OME file (simulated) and an NDTiff-like page order (simulated). Run locally on 2026-11-11 with Python 3.9 and tifffile 2024.8.30: headless suite 493 passed, and every file under `tests/gui` passed, each in its own process ([Decision-0008](Decision-0008-One-process-per-GUI-test-file)). CI not checked on `31adf5cf`. Missing: a real NDTiff file or a real unparseable OME file as a fixture (both are simulated with mocks). `check_movie_channels` and `_path_key`, added after `31adf5cf`, are covered by `tests/test_image_loading_regressions.py`, `tests/gui/test_stack_visualizer_formats.py` and `tests/gui/test_base_components.py`; not run locally. |
| User docs | Partial | `reference/file-formats.rst` lists `.tiff` and `.ome.tiff`, now true on the branch. Missing: it does not describe Z with time being projected, the channel rule, or the warnings. It says Micro-Manager stacks are "deinterlaced automatically", with no such code. MMStack and NDTiff files are read through the tifffile series, and real ones were checked (see Validation on real files). |
| Changelog | Done | The `[Unreleased]` section on `dev` lists every fix, including the channel mismatch message. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Order of channels and frames | `locate_stack` against `load_frames` | Consistent | Both read through `_get_page_plan`. `load_frames` maps image numbers to pages with `_read_images` unless the plan is the identity. |
| Viewers | napari against the Qt viewers | Consistent | napari uses `locate_stack_lazy`/`locate_stack`, the Qt viewers `load_frames`, and both read through the same page plan. |
| Frame count | `auto_load_number_of_frames` against `locate_stack` | Consistent | Both take `plan.n_frames`. The old fallbacks were removed. |
| Eager and lazy loading | `locate_stack`, `locate_stack_lazy` | Consistent | Lazy reads a memory map when the series is contiguous, otherwise frame by frame through `_read_images`. Eager reads `series.asarray()` with the plan's axes. These are separate code paths that agree, checked by `_all_agree` and on real files. |
| Movie lookup | Every call site | Consistent | All go through `get_position_movie_path` or `find_position_movies` (`utils/experiment.py`), which match `.tif` and `.tiff` and take the first in natural order. |
| Errors | Rest of the module | Minor drift | `locate_stack` raises `FileNotFoundError`, `locate_stack_lazy` returns `None` so that the caller falls back, and `load_frames` logs and returns `None`. The segmentation loops now raise a clear `ValueError` through `_require_frames` and `_load_raw_frames`. The Qt viewers (`base_viewer.py`, `channel_offset_viewer.py`) call `check_movie_channels` first, which raises `MovieChannelsMismatchError` with both channel counts when the experiment declares more channels than the movie has. Measurement and tracking still receive `None`. |

## Validation on real files
On 2026-11-11, 52 public TIFFs from Zenodo were each loaded in a generated experiment. Eager, lazy, frame count and the loops were compared on the first, middle and last frames, and all agreed. They were:
- 38 ImageJ, plain tifffile, Nikon RGB, Zeiss, Bio-Formats 5.2 and 6.5, and OME sample files, up to a 1.26 GB Zeiss export.
- 14 Micro-Manager files and folders:
  - an MMStack `Pos0` time-lapse of 200 frames;
  - one file of a split MMStack set;
  - two T-cell stacks, one `TZYX`;
  - NDTiff v2 and v3, an MDA `TCZYX`, Magellan tiles, a non-standard axis, and a 6.2 GB aborted 2-file acquisition.

This found the NDTiff page order fixed in PR #45, and the unparseable OME metadata and padding axes fixed earlier on the branch.

The files are not committed. Still ambiguous:
- Zeiss "5D" exports whose ImageJ metadata says `CYX` with 11 planes. These are read as 11 frames, as the channel rule gives.
- The NDTiff with a non-standard axis, which is read as 20 channels.

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| IMG-10 | A file with several positions (OME `Image`s, or several series of the same image size) loads the first position only. On `dev` this is logged as a warning. In `v1.6.5` it is silent. | The other positions of a multi-position export are dropped. The first one is read correctly. | Export one file per position. | `_build_page_plan` (`n_positions`), `tif.series[0]`; `TestBioformatsMultiPosition` | None |
| IMG-11 | Axes other than T, Z, C and the image plane are read at their first index only, with a warning. These include Magellan tile axes `J`/`K`, `P`, and any generic axis when T and C are already used. | A Magellan tile grid gives its first tile, which may be blank. | Stitch or split before import. | `_to_tzc` (`dropped`), `_build_page_plan`; Magellan NDTiff files checked locally | None |
| IMG-12 | A file tifffile cannot describe at all (no series with Y and X, with or without its OME metadata) has no frame count. | `auto_load_number_of_frames` returns `None`, and `StackVisualizer.locate_image_virtual` (`base_viewer.py`) and `SettingsMeasurements` divide it by 2, raising `TypeError` (still unguarded on `dev`; `check_movie_channels` returns early when there is no page plan). No such file was met among the 52 real files. | Re-save with ImageJ. | `auto_load_number_of_frames`; reported by the code review of the branch, not reproduced on a real file | None |
| IMG-13 | Eager loading of a movie with Z and time reads every slice before projecting. | Opening the 6.2 GB aborted NDTiff (369 × 2 × 16 slices of 512×512) in the eager viewer holds the full stack in memory. The loops and the lazy reader read one time point at a time. | Use napari (lazy), or project before import. | `_load_stack_from_series`, `series.asarray()` then `_reshape_series_to_tyxc` | None |
| IMG-14 | The lazy reader reopens the file for each frame of a compressed or non-contiguous movie, which walks the page headers again. | Scrolling to late frames of a very long compressed movie in napari is slow. Not measured. | Save uncompressed with ImageJ "Save As > Tiff", which is memory-mapped. | `locate_stack_lazy`, `_read_images` with `tifffile.imread(key=...)` | None |

## Resolved limitations
| ID | Limitation | Resolved by |
|---|---|---|
| IMG-1 | The loops assumed pages ordered time, then channel. A channel-first movie (`CTYX`, Bio-Formats `XYZTC`) was read wrongly with no error. | PR #45, merged into `dev` as `570a7b37`. See [Decision-0038](Decision-0038-One-page-plan-for-every-reader). |
| IMG-2 | A movie with Z and time was flattened into one long time axis, and the loops read it differently again. | PR #45 (`570a7b37`). Each time point is the maximum intensity projection of its slices, with a warning. See [Decision-0039](Decision-0039-Z-with-time-is-projected). |
| IMG-3 | With no time axis, more than 5 channels were always taken for time. | PR #45 (`570a7b37`). The experiment's channel count decides. See [Decision-0040](Decision-0040-The-experiment-decides-channels-or-frames). |
| IMG-4 | `.tiff` and `.ome.tiff` were not found, and with several matching movies the file system chose silently. | PR #45 (`570a7b37`). Both are matched, and the first in natural order is used everywhere, with a warning unless the files are one multi-file set. |
| IMG-5 | Lazy reading only worked for one uncompressed, contiguous block, so compressed and all Bio-Formats files were loaded whole. | PR #45 (`570a7b37`). Such files are read frame by frame, leaving IMG-14. |
| IMG-6 | Z with more than 5 channels and no time stacked the slices along Y. | PR #45 (`570a7b37`). Z is taken for time when there is no T, and the channels are kept. |
| IMG-7 | An RGB time-lapse came out with X and the colour channels swapped. | PR #45 (`570a7b37`). The `S` axis is merged into the channels. |
| IMG-8 | A plain TIFF with more pages than its smaller side was read as one frame. | PR #45 (`570a7b37`). Plain files follow the tifffile series, with generic axes of size 1 ignored. |
| IMG-9 | A multi-file OME-TIFF set was read whole by `locate_stack` while the loops read one file, and missing files were zero-filled silently. | PR #45 (`570a7b37`). The loops read each plane from its file. Missing planes are zeros, with a warning. See [Decision-0041](Decision-0041-Missing-planes-are-zeros-with-a-warning). |
| IMG-15 | Micro-Manager NDTiff planes are not stored in file order, so the loops and napari read other pixels than the viewer on Magellan and stitched files. Found on real files during this work. | PR #45 (`570a7b37`). The page plan follows the series for any non-contiguous file. |

## Remaining work
1. Release it: the fixes are on `dev` only.
2. Give `auto_load_number_of_frames` callers a `None` check, or raise a clear error (IMG-12).
3. Read multi-position files position by position, or let the user choose (IMG-10). Decide what tile axes should mean (IMG-11).
4. Project Z slices time point by time point in the eager path (IMG-13). Keep the file open or cache page offsets in the lazy path (IMG-14).
5. Remove the `dtype` argument of `load_frames`, or apply it.
6. Bring `file-formats.rst` in line, through `documentation-writer`: Z with time projected, the channel rule, the warnings, and the Micro-Manager statement.
7. Optionally make the eager path read through the page plan too, so that one path reads pixels instead of three. Deferred in review: the three agree on all tests and real files.

## Related
[Decision 0009](Decision-0009-Frames-returned-as-on-disk), [Decision 0010](Decision-0010-Rescale-before-normalizing), [Decision 0038](Decision-0038-One-page-plan-for-every-reader), [Decision 0039](Decision-0039-Z-with-time-is-projected), [Decision 0040](Decision-0040-The-experiment-decides-channels-or-frames), [Decision 0041](Decision-0041-Missing-planes-are-zeros-with-a-warning), [Experiment projects](Feature-Experiment-projects), [Image filters and normalization](Feature-Image-filters-and-normalization), [Segmentation](Feature-Segmentation), [Measurements](Feature-Measurements)
