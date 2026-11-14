| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | On `dev` since `570a7b37` ([PR #45](https://github.com/celldetective/celldetective/pull/45)), not released; `v1.6.5` has the old reader. IMG-12 and IMG-16 are fixed in local `dev` commits `b7f7262b` and `b89860d7`, not pushed. |
| Verified at | `b89860d7` on `dev` (local), 2026-11-14 |
| Code | `celldetective/utils/image_loaders.py`, `celldetective/utils/experiment.py` |

## Summary
Every viewer and analysis loop of celldetective reads movies through this module. It turns a TIFF of any supported layout into frames shaped `(T, Y, X, C)`, or into the single images the loops ask for. The supported file types and dimensions are listed in the [file formats reference](https://celldetective.readthedocs.io/en/latest/reference/file-formats.html).

## How it works
```mermaid
flowchart LR
    pos["position folder"] --> find["get_position_movie_path (utils/experiment.py)"]
    find --> file[("movie .tif / .tiff / .ome.tif")]
    file --> plan["_get_page_plan → _build_page_plan"]
    file --> series["series.asarray (tifffile)"]
    series -- "pixels" --> eager["locate_stack"]
    plan -- "axes only" --> eager
    plan --> lazy["locate_stack_lazy"]
    plan --> count["auto_load_number_of_frames"]
    plan --> frames["load_frames → _read_images"]
    file -. "no plan: pages in order" .-> count
    file -. "no plan: page k" .-> frames
    eager --> napari["napari"]
    lazy -- "dask array" --> napari
    frames -- "image t * n_channels + c" --> loops["segmentation, measurement, tracking, preprocessing"]
    count -- "frame count, or None" --> loops
    count --> cmf["count_movie_frames"]
    cmf -- "frame count, or MovieUnreadableError" --> qt["Qt viewers, SettingsMeasurements"]
    frames --> qt
```
One page plan per file, built from the tifffile series, maps each image number `t * n_channels + c` to the file and page that hold it, whatever the axis order on disk ([Decision-0038](Decision-0038-One-page-plan-for-every-reader)). Z with time is projected to one image per time point ([Decision-0039](Decision-0039-Z-with-time-is-projected)), the experiment's channel count decides whether an axis is channels or frames ([Decision-0040](Decision-0040-The-experiment-decides-channels-or-frames)), and missing planes are zeros with a warning ([Decision-0041](Decision-0041-Missing-planes-are-zeros-with-a-warning)). The eager reader takes its axes from the plan but its pixels from `series.asarray()`, so pixels are read by three code paths that must agree. A file with no plan has one fallback for both counting and reading: image `k` is page `k`, and the frame count is the pages divided by the channels.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | All four readers handle the layouts in the file formats reference, through `_build_page_plan`. Missing: IMG-10, IMG-11, IMG-17. |
| Library API | Done | `locate_stack`, `locate_stack_lazy`, `locate_labels`, `load_frames`, `auto_load_number_of_frames` and `count_movie_frames` are importable, with docstrings. `load_frames` applies `dtype` when given and keeps the type on disk by default ([Decision-0009](Decision-0009-Frames-returned-as-on-disk)). |
| GUI | N/A | No window of its own; channels and the movie prefix are set in [Experiment projects](Feature-Experiment-projects). |
| Validation | Partial | Checked once by hand on 52 real files from other software (see [Validation on real files](#validation-on-real-files)). Missing: the files are not committed, so the check cannot be rerun. |
| Tests | Partial | `tests/test_image_loading_limitations.py`, `tests/test_image_loading_regressions.py`, `tests/test_image_formats.py`, `tests/gui/test_stack_visualizer_formats.py`. Headless ones run locally at `b89860d7`; the GUI test and CI not run. Missing: NDTiff and unparseable OME files are only mocked; no test opens napari and a Qt viewer on the same file. |
| User docs | Done | `reference/file-formats.rst` rewritten from the code in `b7f7262b`: file types, dimensions, the channel rule, Z projection and the warnings. |
| Changelog | Done | `[Unreleased]` lists the fixes of PR #45, IMG-12, IMG-16 and `dtype`. |

## Consistency
| Aspect | Compared with | Rating | Evidence | Enforced by |
|---|---|---|---|---|
| Eager, lazy, frame count and loops return the same pixels | Each other | Consistent | All four take their axes from `_get_page_plan`; for the eager reader's pixels and files with no plan, see How it works. | `TestReadersAgreeAfterFixes._all_agree`, `TestMetadataLayouts`; `TestNoFrameCount` without a plan |
| Channel-first files are read in the right order | `locate_stack` | Consistent | `load_frames` maps image numbers through `_read_images` unless the plan is the identity. | `TestChannelFirstPageOrder`, `TestBioformatsChannelFirst` |
| napari and the Qt viewers show the same frame | Each other | Consistent | By reading: napari uses `locate_stack_lazy` or `locate_stack`, the Qt viewers `load_frames`, so they agree when the readers do. | Indirectly, by `_all_agree` on the readers; nothing opens both viewers |
| Every call site finds the same movie | Each other | Consistent | All go through `get_position_movie_path` or `find_position_movies`: `.tif` and `.tiff`, first in natural order. | `TestMovieLookup`, `TestSeveralMatchingMovies` |
| Unreadable input gives a clear error | The rest of the package | Minor drift | Segmentation raises through `_require_frames`, the viewers through `check_movie_channels` and `count_movie_frames`. Measurement and tracking receive `None`. | `TestUnreadableFrameInSegmentation`, `TestStackVisualizerChannelMismatch`, `TestNoFrameCount`; nothing for measurement and tracking |

## Changing it
- **To support a new layout or axis:** the axes are interpreted in `_build_page_plan`, `_to_tzc` and `_effective_axes`. Add a case to `TestReadersAgreeAfterFixes` that calls `_all_agree`; Bio-Formats-style files can be written with `tests/bioformats_ome.py`.
- **To change which movie a position uses:** `get_position_movie_path` and `find_position_movies` in `utils/experiment.py`, guarded by `TestMovieLookup` and `TestSeveralMatchingMovies`.
- **To read images in a new place:** call `load_frames` or `locate_stack_lazy`, and count frames with `auto_load_number_of_frames`, or `count_movie_frames` in a window that cannot go on without a count. Do not read pages by index with `tifffile.imread(key=...)` or count pages yourself: the page order on disk is not the image order, for channel-first files (IMG-1) and NDTiff (IMG-15).
- **Do not** assume a channel axis without time is channels (IMG-3, [Decision-0040](Decision-0040-The-experiment-decides-channels-or-frames)), or that the files of a multi-file set compare equal as paths: use `_path_key` (Windows short names).

## Depends on
| Library | What relies on it | Declared | Risk |
|---|---|---|---|
| tifffile | `TiffFile.series`, its axes and pages, from which the page plan is built | `requirements.txt`, `>=2024.8.30`, the oldest version CI tests | High: IMG-18 |
| dask | `locate_stack_lazy` | `requirements.txt`, `>=2024.8.0` | Low: without it the lazy reader returns `None` and napari falls back to eager loading |
| natsort | Which movie is first when several match | `requirements.txt`, unpinned | Low |

## Validation on real files
On 2026-11-11, with tifffile 2024.8.30, the four readers agreed on the first, middle and last frames of 52 public TIFFs from Zenodo:
- 38 ImageJ, plain tifffile, Nikon RGB, Zeiss, Bio-Formats 5.2 and 6.5, and OME sample files, up to a 1.26 GB Zeiss export;
- 14 Micro-Manager files: MMStack time-lapses and split sets, NDTiff v2 and v3, an MDA `TCZYX`, Magellan tiles, and a 6.2 GB aborted acquisition.

Agreeing is not the same as being right: two files are read as their axis labels say, which may not be what they hold (IMG-17).

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| IMG-10 | A file with several positions (OME `Image`s, or several series of the same image size) loads its first position only, with a warning. | The other positions of a multi-position export are dropped. | Export one file per position. | `_build_page_plan` (`n_positions`), `tif.series[0]`; `TestBioformatsMultiPosition` | None |
| IMG-11 | Axes other than T, Z, C and the image plane are read at their first index only, with a warning: Magellan tiles `J`/`K`, `P`, and generic axes when T and C are taken. | A Magellan tile grid gives its first tile, which may be blank. | Stitch or split before import. | `_to_tzc` (`dropped`); Magellan files checked locally | None |
| IMG-13 | The eager reader loads every Z slice of a movie with Z and time before projecting. | The 6.2 GB NDTiff (369 × 2 × 16 slices) is held whole in memory by the eager viewer. The loops and the lazy reader read one time point at a time. | Use napari, or project before import. | `_load_stack_from_series`, `series.asarray()` | None |
| IMG-14 | The lazy reader reopens the file for each frame of a compressed or non-contiguous movie. | Scrolling to late frames of a long compressed movie in napari is slow. Not measured. | Save uncompressed with ImageJ, which is memory-mapped. | `locate_stack_lazy`, `_read_images` | None |
| IMG-17 | Axes come from the file's labels and the channel rule, never its content. Suspected wrong on two real files: Zeiss "5D" exports labelled `CYX` (11 planes) read as 11 frames, an NDTiff with a non-standard axis as 20 channels. | Wrong labels swap or merge frames and channels with no error. | Check frame and channel counts in the viewer. | `_to_tzc`, [Decision-0040](Decision-0040-The-experiment-decides-channels-or-frames); real files, not committed | None |
| IMG-18 | tifffile has a lower bound only, so any newer release is installed. | A release that parses a format differently changes the pixels read, with no error. Tests catch it only for the layouts they write. | Keep tifffile at a version CI passed with. | `requirements.txt` | None |

## Resolved limitations
IMG-1 to IMG-9 and IMG-15 were fixed together in [PR #45](https://github.com/celldetective/celldetective/pull/45), IMG-12 and IMG-16 in `b7f7262b` and `b89860d7`; the PR, the commits and the CHANGELOG describe them.

| ID | Guarded by | Resolved by |
|---|---|---|
| IMG-1 | `TestChannelFirstPageOrder`, `TestBioformatsChannelFirst` | [Decision-0038](Decision-0038-One-page-plan-for-every-reader) |
| IMG-2 | `TestZAndTime` | [Decision-0039](Decision-0039-Z-with-time-is-projected) |
| IMG-3 | `TestManyChannelsWithoutTime` | [Decision-0040](Decision-0040-The-experiment-decides-channels-or-frames) |
| IMG-4 | `TestSeveralMatchingMovies` | `get_position_movie_path` |
| IMG-5 | `TestCompressedLazy`, `TestBioformatsLazy` | `_read_images`, leaving IMG-14 |
| IMG-6 | `TestZWithManyChannels` | `_to_tzc` |
| IMG-7 | `TestRGBTimeLapse` | `_to_tzc` (`S` axis) |
| IMG-8 | `TestNoMetadataLongMovie` | `_to_tzc` |
| IMG-9 | `TestBioformatsMultiFile` | [Decision-0041](Decision-0041-Missing-planes-are-zeros-with-a-warning) |
| IMG-12 | `TestNoFrameCount` | `auto_load_number_of_frames` (page count), `count_movie_frames` |
| IMG-15 | `TestReadersAgreeAfterFixes.test_series_pages_out_of_file_order` (mocked NDTiff) | [Decision-0038](Decision-0038-One-page-plan-for-every-reader) |
| IMG-16 | Nothing | `requirements.txt`, leaving IMG-18 |

## Remaining work
1. Replace the NDTiff and unparseable-OME mocks with small real files as fixtures.
2. Fix IMG-10, and decide what IMG-11's tile axes and the two IMG-17 files should give.
3. Fix IMG-13 and IMG-14.
4. Fix IMG-18: an upper bound on tifffile, raised when CI passes with a new release.
5. Optionally read the eager reader's pixels through the plan (see How it works). Deferred in review of PR #45: the readers agree everywhere checked.

## Related
[Decision 0009](Decision-0009-Frames-returned-as-on-disk), [Decision 0010](Decision-0010-Rescale-before-normalizing), [Experiment projects](Feature-Experiment-projects), [Image filters and normalization](Feature-Image-filters-and-normalization), [Segmentation](Feature-Segmentation), [Measurements](Feature-Measurements)
