| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | On `dev` since `570a7b37` ([PR #45](https://github.com/celldetective/celldetective/pull/45)), not released. `v1.6.5` has the old reader, with IMG-1 to IMG-9 open. |
| Verified at | `14cececc` on `dev`, 2026-11-14 |
| Code | `celldetective/utils/image_loaders.py`, `celldetective/utils/experiment.py` |

## Summary
Every step of celldetective reads movies through this module: napari and the Qt viewers, and the segmentation, measurement, tracking and preprocessing loops. It turns a TIFF of any supported layout into frames shaped `(T, Y, X, C)`, or into the single images the loops ask for. The supported file types and dimensions are listed in the [file formats reference](https://celldetective.readthedocs.io/en/latest/reference/file-formats.html).

## How it works
```mermaid
flowchart LR
    pos["position folder"] --> find["get_position_movie_path (utils/experiment.py)"]
    find --> file[("movie .tif / .tiff / .ome.tif")]
    file --> plan["_get_page_plan → _build_page_plan"]
    plan --> eager["locate_stack"]
    plan --> lazy["locate_stack_lazy"]
    plan --> count["auto_load_number_of_frames"]
    plan --> frames["load_frames → _read_images"]
    eager --> napari["napari"]
    lazy -- "dask array" --> napari
    frames -- "image t * n_channels + c" --> loops["segmentation, measurement, tracking loops"]
    frames --> qt["Qt viewers (base_viewer.py)"]
```
One page plan per file, built from the tifffile series, maps each image number `t * n_channels + c` to the file and page that hold it, whatever the axis order on disk ([Decision-0038](Decision-0038-One-page-plan-for-every-reader)). Z with time is projected to one image per time point ([Decision-0039](Decision-0039-Z-with-time-is-projected)), the experiment's channel count decides whether an axis is channels or frames ([Decision-0040](Decision-0040-The-experiment-decides-channels-or-frames)), and missing planes are zeros with a warning ([Decision-0041](Decision-0041-Missing-planes-are-zeros-with-a-warning)). The eager reader still reads `series.asarray()` rather than going through the plan, so there are three code paths that must agree.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | All four readers handle the layouts in the file formats reference, through `_build_page_plan`. Missing: multi-position files (IMG-10) and axes beyond T, Z, C (IMG-11). |
| Library API | Partial | `locate_stack`, `locate_stack_lazy`, `locate_labels`, `load_frames` and `auto_load_number_of_frames` are importable, with docstrings. Missing: `load_frames` accepts `dtype` and ignores it (`return frames  # .astype(dtype)`); `auto_load_number_of_frames` can return `None` (IMG-12). |
| GUI | N/A | No window of its own; channels and the movie prefix are set in [Experiment projects](Feature-Experiment-projects). |
| Validation | Partial | 52 real files from other software read the same pixels in every reader (see [Validation on real files](#validation-on-real-files)). Missing: a one-off manual check; the files are not committed, so it cannot be repeated. |
| Tests | Partial | `tests/test_image_loading_limitations.py` (one test per resolved limitation), `tests/test_image_loading_regressions.py`, `tests/test_image_formats.py` and `tests/gui/test_stack_visualizer_formats.py`. CI green at `14cececc`. Missing: NDTiff and unparseable OME files are only simulated with mocks; no test opens napari and a Qt viewer on the same file. |
| User docs | Partial | `reference/file-formats.rst` lists `.tiff` and `.ome.tiff`. Missing: Z projection, the channel rule and the warnings; it says Micro-Manager stacks are "deinterlaced automatically", which no code does. |
| Changelog | Done | `[Unreleased]` lists every fix, including the channel mismatch message. |

## Consistency
| Aspect | Compared with | Rating | Evidence | Enforced by |
|---|---|---|---|---|
| Eager, lazy, frame count and loops return the same pixels | Each other | Consistent | All four start from `_get_page_plan`; eager reads `series.asarray()`, the others read pages through the plan. | `TestReadersAgreeAfterFixes._all_agree`, `TestMetadataLayouts` |
| Channel-first files are read in the right order | `locate_stack` | Consistent | `load_frames` maps image numbers through `_read_images` unless the plan is the identity. | `TestChannelFirstPageOrder`, `TestBioformatsChannelFirst` |
| napari and the Qt viewers show the same frame | Each other | Consistent | napari uses `locate_stack_lazy` or `locate_stack`, the Qt viewers `load_frames`. | Indirectly, by `_all_agree` on the readers; nothing opens both viewers |
| Every call site finds the same movie | Each other | Consistent | All go through `get_position_movie_path` or `find_position_movies`: `.tif` and `.tiff`, first in natural order. | `TestMovieLookup`, `TestSeveralMatchingMovies` |
| Unreadable input gives a clear error | The rest of the package | Minor drift | Segmentation raises through `_require_frames`, the viewers through `check_movie_channels`. Measurement and tracking receive `None`. | `TestUnreadableFrameInSegmentation`, `TestStackVisualizerChannelMismatch`; nothing for measurement and tracking |

## Changing it
- **To support a new layout or axis:** the axes are interpreted in `_build_page_plan`, `_to_tzc` and `_effective_axes`. Add a case to `TestReadersAgreeAfterFixes` that calls `_all_agree`; Bio-Formats-style files can be written with `tests/bioformats_ome.py`.
- **To change which movie a position uses:** `get_position_movie_path` and `find_position_movies` in `utils/experiment.py`, guarded by `TestMovieLookup` and `TestSeveralMatchingMovies`.
- **To read images in a new place:** call `load_frames` or `locate_stack_lazy`. Do not read pages by index with `tifffile.imread(key=...)` or count pages yourself: the page order on disk is not the image order (IMG-1, IMG-15). `channel_offset_viewer.py` still falls back to a whole-file `imread` when the frame count is `None`.
- **Do not** assume a channel axis without time is channels (IMG-3, [Decision-0040](Decision-0040-The-experiment-decides-channels-or-frames)), or that the files of a multi-file set compare equal as paths: use `_path_key` (Windows short names).

## Depends on
| Library | What relies on it | Declared | Risk |
|---|---|---|---|
| tifffile | `TiffFile.series`, its axes and pages, from which the page plan is built | Not declared: arrives through other dependencies, unpinned | A release that parses a format differently changes which pixels are read, with no error (IMG-16) |
| dask | `locate_stack_lazy` | Not declared: arrives through napari | Without it the lazy reader returns `None` and napari falls back to eager loading |
| natsort | Which movie is first when several match | `requirements.txt`, unpinned | Low |

## Validation on real files
On 2026-11-11, 52 public TIFFs from Zenodo were loaded in a generated experiment, and eager, lazy, frame count and loops compared on the first, middle and last frames. All agreed, with tifffile 2024.8.30:
- 38 ImageJ, plain tifffile, Nikon RGB, Zeiss, Bio-Formats 5.2 and 6.5, and OME sample files, up to a 1.26 GB Zeiss export;
- 14 Micro-Manager files: MMStack time-lapses and split sets, NDTiff v2 and v3, an MDA `TCZYX`, Magellan tiles, and a 6.2 GB aborted acquisition.

Still ambiguous: Zeiss "5D" exports whose ImageJ metadata says `CYX` with 11 planes are read as 11 frames, as the channel rule gives; an NDTiff with a non-standard axis is read as 20 channels.

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| IMG-10 | A file with several positions (OME `Image`s, or several series of the same image size) loads its first position only, with a warning. | The other positions of a multi-position export are dropped. | Export one file per position. | `_build_page_plan` (`n_positions`), `tif.series[0]`; `TestBioformatsMultiPosition` | None |
| IMG-11 | Axes other than T, Z, C and the image plane are read at their first index only, with a warning: Magellan tiles `J`/`K`, `P`, and generic axes when T and C are taken. | A Magellan tile grid gives its first tile, which may be blank. | Stitch or split before import. | `_to_tzc` (`dropped`); Magellan files checked locally | None |
| IMG-12 | A file tifffile cannot describe (no series with Y and X) has no frame count. | `auto_load_number_of_frames` returns `None`, which `base_viewer.py` and `_settings_measurements.py` divide by 2, raising `TypeError`. Not met among the 52 real files. | Re-save with ImageJ. | `auto_load_number_of_frames`; `StackVisualizer`, `SettingsMeasurements` | None |
| IMG-13 | The eager reader loads every Z slice of a movie with Z and time before projecting. | The 6.2 GB NDTiff (369 × 2 × 16 slices) is held whole in memory by the eager viewer. The loops and the lazy reader read one time point at a time. | Use napari, or project before import. | `_load_stack_from_series`, `series.asarray()` | None |
| IMG-14 | The lazy reader reopens the file for each frame of a compressed or non-contiguous movie. | Scrolling to late frames of a long compressed movie in napari is slow. Not measured. | Save uncompressed with ImageJ, which is memory-mapped. | `locate_stack_lazy`, `_read_images` | None |
| IMG-16 | tifffile, which decides how every file's axes and pages are read, is not declared in `requirements.txt` or `setup.py`. | The installed version depends on other packages. A tifffile release that reads a format differently changes the pixels a step receives, without an error; the tests catch it only for the layouts they write. | Keep tifffile at the version validated above in your environment. | `requirements.txt`, `setup.py` `install_requires` | None |

## Resolved limitations
IMG-1 to IMG-9 and IMG-15 were fixed together in [PR #45](https://github.com/celldetective/celldetective/pull/45); its description and the CHANGELOG have the details. Each has a test in `tests/test_image_loading_limitations.py`.

| ID | Limitation | Resolved by |
|---|---|---|
| IMG-1 | Loops assumed pages ordered time then channel; channel-first files were read wrongly. | [Decision-0038](Decision-0038-One-page-plan-for-every-reader) |
| IMG-2 | Z with time was flattened into one time axis. | [Decision-0039](Decision-0039-Z-with-time-is-projected) |
| IMG-3 | Without time, more than 5 channels were taken for frames. | [Decision-0040](Decision-0040-The-experiment-decides-channels-or-frames) |
| IMG-4 | `.tiff` and `.ome.tiff` were not found; several matches were chosen by the file system. | `get_position_movie_path` |
| IMG-5 | Only uncompressed contiguous files loaded lazily. | `_read_images`, leaving IMG-14 |
| IMG-6 | Z with more than 5 channels stacked slices along Y. | `_to_tzc` (Z taken for time) |
| IMG-7 | RGB time-lapses had X and colours swapped. | `_to_tzc` (`S` axis) |
| IMG-8 | A plain TIFF with more pages than its smaller side was read as one frame. | `_to_tzc` (generic axes of size 1 ignored) |
| IMG-9 | Multi-file OME sets were read differently by viewer and loops; missing files were zero-filled silently. | [Decision-0041](Decision-0041-Missing-planes-are-zeros-with-a-warning) |
| IMG-15 | NDTiff planes are not stored in file order, so loops and napari read other pixels than the viewer. | [Decision-0038](Decision-0038-One-page-plan-for-every-reader) |

## Remaining work
1. Fix IMG-12: a `None` check in the callers, or a clear error from `auto_load_number_of_frames`.
2. Fix IMG-16: declare tifffile, and dask, in `requirements.txt` with a lower bound.
3. Add small real NDTiff and unparseable OME files as test fixtures, replacing the mocks.
4. Fix IMG-10 and decide what IMG-11's tile axes should mean.
5. Fix IMG-13 and IMG-14.
6. Remove or apply the `dtype` argument of `load_frames`.
7. Bring `file-formats.rst` in line, through `documentation-writer`.
8. Optionally make the eager reader go through the page plan, so one path reads pixels instead of three. Deferred in review of PR #45: the three agree on all tests and real files.

## Related
[Decision 0009](Decision-0009-Frames-returned-as-on-disk), [Decision 0010](Decision-0010-Rescale-before-normalizing), [Experiment projects](Feature-Experiment-projects), [Image filters and normalization](Feature-Image-filters-and-normalization), [Segmentation](Feature-Segmentation), [Measurements](Feature-Measurements)
