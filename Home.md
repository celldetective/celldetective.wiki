Welcome to the celldetective wiki!

This is the project's engineering record: why it is built this way, how finished each development is, what it does not handle, and what the next release commits to. User documentation is on [readthedocs](https://celldetective.readthedocs.io).

## The software at a glance

A biologist's analysis moves through these steps, and each page says how finished that step is, what it does not handle and what its results cannot be taken to mean.

| Step | Pages |
|---|---|
| Install and set up a project | [Packaging and installation](Feature-Packaging-and-installation), [Experiment projects](Feature-Experiment-projects) |
| Read and prepare the movies | [Image loading](Feature-Image-loading), [Preprocessing](Feature-Preprocessing), [Image filters and normalization](Feature-Image-filters-and-normalization) |
| Find and follow single cells | [Segmentation](Feature-Segmentation), [Tracking](Feature-Tracking), [Manual correction](Feature-Manual-correction), [Batch processing](Feature-Batch-processing) |
| Describe each cell | [Measurements](Feature-Measurements), [Event detection](Feature-Event-detection), [Annotators and viewers](Feature-Annotators-and-viewers), [Table schema](Feature-Table-schema) |
| Relate cells to each other | [Neighborhoods and pairs](Feature-Neighborhoods-and-pairs), [Neighborhood unification](Feature-Neighborhood-unification) |
| Explore and conclude | [Table explorer](Feature-Table-explorer), [Population plots](Feature-Population-plots), [Contact survival](Feature-Contact-survival), [Hazard model](Feature-Hazard-model), [Attraction tests](Feature-Attraction-tests) |
| Train and check | [Model training](Feature-Model-training), [Synthetic experiments](Feature-Synthetic-experiments), [Demos and datasets](Feature-Demos-and-datasets) |
| What holds it together | [GUI foundations](Feature-GUI-foundations), [Test suite and CI](Feature-Test-suite-and-CI) |

<!-- wiki:generated:start -->
## Releases

| Release | Status | Goal |
|---|---|---|
| [1.7.0](Release-1-7-0) | Planning | Proposed: bring the contact analysis work (hazard model, contact survival, attraction tests) to biologists, on one neighborhood implementation, together with the annotator refactor and fixes waiting on `dev`. |

## Features

| Feature | Status | Consistency | Availability | Verified at |
|---|---|---|---|---|
| [Annotators and viewers](Feature-Annotators-and-viewers) | Partial | Consistent | On `dev` (PR #41, `1d98402`), not on `main`. The branch `feat/contact-hazard-synthetic` holds an older pre-review copy that conflicts with it. | `e5ce790` on `dev`, 2026-11-02 |
| [Attraction tests](Feature-Attraction-tests) | Partial | Minor drift | `shift_tracks`, `arrival_test`, `approach_bias` committed on `feat/contact-hazard-synthetic` only. The other tests, `per_condition` and the whole spatial relations window are uncommitted. | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| [Batch processing](Feature-Batch-processing) | Partial | Divergent | Released: `unified_process.py`, `workers.py` and `log_manager.py` are unchanged since `v1.6.5`. `process_block.py` differs on `dev` and on this branch. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Contact survival](Feature-Contact-survival) | Partial | Minor drift | Uncommitted working tree only: on no branch and not pushed. | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| [Demos and datasets](Feature-Demos-and-datasets) | Partial | Minor drift | Released: `processes/downloader.py` and `links/zenodo.json` are unchanged since `v1.6.5`. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Event detection](Feature-Event-detection) | Partial | Divergent | Released in `v1.6.5`. `dev` adds sliding windows for long tracks, one status rule, and since `ec03c21d` the changes of [PR #43](https://github.com/celldetective/celldetective/pull/43). None of these is released yet. Fixes for the open items are on branch `fix/event-open-points`, uncommitted, not on `dev` (see Remaining work). | `ec03c21d` on `dev`, 2026-11-08 |
| [Experiment projects](Feature-Experiment-projects) | Partial | Minor drift | Released: `configure_new_exp.py`, `control_panel.py` and `InitWindow.py` are unchanged since `v1.6.5`. `utils/experiment.py` differs on both `dev` and this branch. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [GUI foundations](Feature-GUI-foundations) | Partial | Minor drift | Released. Since `v1.6.5`, `control_panel_block.py` and `components.py` changed on this branch, and `figure_canvas.py` and `gui_utils.py` have uncommitted changes. | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Hazard model](Feature-Hazard-model) | Partial | Divergent | Branch `feat/contact-hazard-synthetic` only: not on `main` or `dev`, in no tag. Lag scan, delay range and event rates are uncommitted | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| [Image filters and normalization](Feature-Image-filters-and-normalization) | Partial | Minor drift | `filters.py` and `normalization.py` are released and unchanged since `v1.6.5`. `contrast.py` is new since `v1.6.5`, on `dev` and this branch (`42c45bd3`). | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Image loading](Feature-Image-loading) | Partial | Consistent | Fixed on [PR #45](https://github.com/celldetective/celldetective/pull/45) (`fix: image loading limitations IMG-1 to IMG-10`, draft into `dev`, branch `test/image-loading-limitations` at `31adf5cf`), not merged. `dev` and the released `v1.6.5` still have the old behaviour, with IMG-1 to IMG-9 open. | `31adf5cf` on `fix/image-loading-limitations` (pushed as `test/image-loading-limitations`), 2026-11-11 |
| [Manual correction](Feature-Manual-correction) | Partial | Consistent | Released in `v1.6.5`. The fixes below are on `dev` since PR #46 (squash-merged as `14cececc`, 2026-11-12; branch commits `f30ed8e1` to `063a6c39`), not yet on `main` or in a release. On `v1.6.5` the two bugs in Core behaviour are still present. | `14cececc` on `dev`, 2026-11-12 |
| [Measurements](Feature-Measurements) | Partial | Minor drift | Released: `measure.py`, `extra_properties.py` and `measure_cells.py` are unchanged since `v1.6.5`. `_settings_measurements.py` differs on `dev` and on this branch. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Model training](Feature-Model-training) | Partial | Not assessed | Released: training processes, settings windows and `downloaders.py` are unchanged since `v1.6.5`, on `dev` and on this branch. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Neighborhood unification](Feature-Neighborhood-unification) | Partial | Minor drift | Branch `feat/contact-hazard-synthetic` only (`f2ab728`, `59bc7c5`). Conflicts with `dev`, which patched the old copies. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| [Neighborhoods and pairs](Feature-Neighborhoods-and-pairs) | Partial | Minor drift | Released in `v1.6.5` as an older implementation. The code read here is only on `feat/contact-hazard-synthetic`; see [Neighborhood unification](Feature-Neighborhood-unification). | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Packaging and installation](Feature-Packaging-and-installation) | Partial | Minor drift | Released: `setup.py`, `requirements.txt` and `__main__.py` are unchanged since `v1.6.5`. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Population plots](Feature-Population-plots) | Partial | Minor drift | Released: `plot_signals_ui.py` and `plot_measurements.py` are unchanged since `v1.6.5`. `survival_ui.py`, `generic_signal_plot.py` and `events.py` have uncommitted changes, covered by [Contact survival](Feature-Contact-survival). | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Preprocessing](Feature-Preprocessing) | Partial | Minor drift | Branch only: this page describes `fix/preprocessing-integrity`, a branch on top of `dev`, pushed but not merged. Released `v1.6.5` and `dev` still have the bugs the branch fixes: truncated stacks on interruption, silent double correction, uneven wells breaking a batch, and failures that look like success. | `e0d22cb` on `fix/preprocessing-integrity`, 2026-11-04 |
| [Segmentation](Feature-Segmentation) | Partial | Minor drift | Released: `segmentation.py`, `segment_cells.py`, `seg_model_loader.py` and `thresholds_gui.py` are unchanged since `v1.6.5`, on `dev` and on this branch. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Synthetic experiments](Feature-Synthetic-experiments) | Partial | Not assessed | Branch `feat/contact-hazard-synthetic` only. The notebook also has uncommitted changes that need uncommitted library code. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| [Table explorer](Feature-Table-explorer) | Partial | Minor drift | Released, with 132 changed lines in `tableUI.py` on this branch for contact episodes. `utils/stats.py` and `table_ops/_maths.py` are unchanged since `v1.6.5`. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Table schema](Feature-Table-schema) | Partial | Divergent | Released. On this branch `data_cleaning.py` gains contact episode code (`e935e059`), and `v1.6.5` lacks the `numeric_only` fix of `dev`. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Test suite and CI](Feature-Test-suite-and-CI) | Partial | Divergent | Released, with `tests/` larger on `dev` and this branch. Six test files have uncommitted changes. `test.yml` moved from `unittest` to `pytest` on `dev` and this branch, not in `v1.6.5`. | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| [Tracking](Feature-Tracking) | Partial | Minor drift | Released: `track_cells.py` and `_settings_tracking.py` are unchanged since `v1.6.5`. `tracking.py` has a 7-line fix on `dev` (`660d6ce`) that this branch lacks. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |

## Decisions

| Decision | Status | Date |
|---|---|---|
| [0043 Curves are tested on pooled cells](Decision-0043-Curves-are-tested-on-pooled-cells) | Accepted | 2026-11-12 |
| [0042 One position viewer at a time](Decision-0042-One-position-viewer-at-a-time) | Accepted | 2026-11-12 |
| [0041 Missing planes are zeros with a warning](Decision-0041-Missing-planes-are-zeros-with-a-warning) | Proposed | 2026-11-11 |
| [0040 The experiment decides channels or frames](Decision-0040-The-experiment-decides-channels-or-frames) | Accepted | 2026-11-10 |
| [0039 Z with time is projected](Decision-0039-Z-with-time-is-projected) | Proposed | 2026-11-11 |
| [0038 One page plan for every reader](Decision-0038-One-page-plan-for-every-reader) | Proposed | 2026-11-11 |
| [0037 Repeat edge values in training and inference](Decision-0037-Repeat-edge-values-in-training-and-inference) | Accepted | 2026-11-09 |
| [0036 A pair model runs on chosen populations](Decision-0036-A-pair-model-runs-on-chosen-populations) | Accepted | 2026-11-09 |
| [0035 Long tracks keep the earliest event](Decision-0035-Long-tracks-keep-the-earliest-event) | Accepted | 2026-11-08 |
| [0034 Viewer time shifts resolve on save](Decision-0034-Viewer-time-shifts-resolve-on-save) | Accepted | 2026-11-08 |
| [0033 New event classes are not prefilled as events](Decision-0033-New-event-classes-are-not-prefilled-as-events) | Accepted | 2026-11-08 |
| [0032 Survival from the movie start leaves out side entries](Decision-0032-Survival-from-the-movie-start-leaves-out-side-entries) | Accepted | 2026-11-08 |
| [0031 A cell entering from the side has no first detection time](Decision-0031-A-cell-entering-from-the-side-has-no-first-detection-time) | Accepted | 2026-11-08 |
| [0030 A unique state has no event time](Decision-0030-A-unique-state-has-no-event-time) | Accepted | 2026-11-08 |
| [0029 Survival needs an observed reference](Decision-0029-Survival-needs-an-observed-reference) | Accepted | 2026-11-08 |
| [0028 Class 2 has no event time](Decision-0028-Class-2-has-no-event-time) | Accepted | 2026-11-08 |
| [0027 Arrival already past the condition is an event](Decision-0027-Arrival-already-past-the-condition-is-an-event) | Accepted | 2026-11-08 |
| [0026 Faster than a frame is a fast event](Decision-0026-Faster-than-a-frame-is-a-fast-event) | Superseded | 2026-11-08 |
| [0025 Time 0 is a valid event time](Decision-0025-Time-0-is-a-valid-event-time) | Accepted | 2026-11-07 |
| [0024 One R2 threshold default](Decision-0024-One-R2-threshold-default) | Accepted | 2026-11-07 |
| [0023 Transition at first observed frame is class 2](Decision-0023-Transition-at-first-observed-frame-is-class-2) | Accepted | 2026-11-07 |
| [0022 One implementation of model event detection](Decision-0022-One-implementation-of-model-event-detection) | Accepted | 2026-11-07 |
| [0021 Status is the step from class and time](Decision-0021-Status-is-the-step-from-class-and-time) | Accepted | 2026-11-07 |
| [0020 Class 2 means no usable event time](Decision-0020-Class-2-means-no-usable-event-time) | Accepted | 2026-11-07 |
| [0019 One progress window for a list of corrections](Decision-0019-One-progress-window-for-a-list-of-corrections) | Accepted | 2026-11-04 |
| [0018 Model free background from the whole well](Decision-0018-Model-free-background-from-the-whole-well) | Accepted | 2026-11-04 |
| [0017 Black level in the fit](Decision-0017-Black-level-in-the-fit) | Accepted | 2026-11-04 |
| [0016 Measurements skip unfittable frames](Decision-0016-Measurements-skip-unfittable-frames) | Accepted | 2026-11-03 |
| [0015 Chained corrections read per position](Decision-0015-Chained-corrections-read-per-position) | Accepted | 2026-11-03 |
| [0014 Keep the previous frame as registration reference](Decision-0014-Keep-the-previous-frame-as-registration-reference) | Accepted | 2026-11-03 |
| [0013 Warn before correcting a corrected stack](Decision-0013-Warn-before-correcting-a-corrected-stack) | Accepted | 2026-11-03 |
| [0012 Flatten illumination before registration](Decision-0012-Flatten-illumination-before-registration) | Accepted | 2026-11-03 |
| [0011 Unmasked intensity in regionprops](Decision-0011-Unmasked-intensity-in-regionprops) | Accepted | 2025-01-26 |
| [0010 Rescale before normalizing](Decision-0010-Rescale-before-normalizing) | Accepted | 2026-06-25 |
| [0009 Frames returned as on disk](Decision-0009-Frames-returned-as-on-disk) | Accepted | 2026-09-19 |
| [0008 One process per GUI test file](Decision-0008-One-process-per-GUI-test-file) | Accepted | 2026-09-07 |
| [0007 Processes for the GUI](Decision-0007-Processes-for-the-GUI) | Accepted | 2024-10-15 |
| [0006 Models in the package folder](Decision-0006-Models-in-the-package-folder) | Accepted | 2023-07-13 |
| [0005 bTrack as the default tracker](Decision-0005-bTrack-as-the-default-tracker) | Accepted | 2023-07-13 |
| [0004 Pickled neighbor lists](Decision-0004-Pickled-neighbor-lists) | Accepted | 2024-01-02 |
| [0003 Per position CSV tables](Decision-0003-Per-position-CSV-tables) | Accepted | 2023-07-26 |
| [0002 Plate style experiment folders](Decision-0002-Plate-style-experiment-folders) | Accepted | 2023-07-17 |
| [0001 One neighborhood implementation](Decision-0001-One-neighborhood-implementation) | Proposed | 2026-10-15 |

## Concepts

| Concept | Status | Updated |
|---|---|---|
| [Comparing curves](Concept-Comparing-curves) | Accepted | 2026-11-12 |
| [Default tracker](Concept-Default-tracker) | Exploring | 2026-11-03 |
| [Event classes and status](Concept-Event-classes-and-status) | Accepted | 2026-11-09 |
| [Meta analysis across experiments](Concept-Meta-analysis-across-experiments) | Exploring | 2026-11-12 |
| [More than two populations](Concept-More-than-two-populations) | Exploring | 2026-11-02 |

See also [Known limitations](Known-Limitations).
<!-- wiki:generated:end -->
