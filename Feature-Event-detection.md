| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Divergent |
| Availability | Released in `v1.6.5`. `dev` adds sliding windows for long tracks, one status rule, and since `ec03c21d` the changes of [PR #43](https://github.com/celldetective/celldetective/pull/43). None of these is released yet. Fixes for the open items are on branch `fix/event-open-points`, uncommitted, not on `dev` (see Remaining work). |
| Verified at | `ec03c21d` on `dev`, 2026-11-08 |
| Code | `celldetective/signals.py`, `celldetective/event_detection_models.py`, `celldetective/processes/detect_events.py`, `celldetective/processes/detect_pair_events.py`, `celldetective/utils/signal_windowing.py`, `celldetective/utils/event_status.py`, `celldetective/measure.py`, `celldetective/gui/classifier_widget.py` |

## Summary
Finds whether and when an event happens to each tracked cell, writing `class_<event>`, `t_<event>` and `status_<event>`. There are two routes:
- **Model route:** a deep learning model reads single-cell traces.
- **Condition route:** a user-written condition gives a per-frame binary signal, kept as `inst_status_<event>`, and a step function fit gives the time.

Class 0 means the event was observed, 1 no event, and 2 "no usable event time": the event happened before the cell was observed, or the track cannot be used. `status_<event>` is always the step built from class and time. Users can correct results in the [annotators](Feature-Annotators-and-viewers). The [events guide](https://celldetective.readthedocs.io/en/latest/signals-and-events.html) covers usage. The rules in force and their reasons are in [Concept-Event-classes-and-status](Concept-Event-classes-and-status).

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Both routes read, single cells and pairs. `predict_events_sliding_window` scans long tracks. Pair detection runs in a process (`PairSignalAnalysisProcess`, started from `interactions_block.py`). Missing: no pair model is listed in `celldetective/links/zenodo.json`, and the open items of Remaining work (pairs across populations, time shifts in the viewer). |
| Library API | Done | `analyze_signals`, `analyze_pair_signals`, `detect_events_with_model`, `SignalDetectionModel`, `classify_cells_from_query`, `classify_tracks_from_query`, `interpret_track_classification`. |
| GUI | Done | `ClassifierWidget`, with the R² slider at 0.5, and model choice in the process panel. Tests exist in `tests/gui/test_classifier_widget.py` (44). |
| Validation | Partial | `tests/test_signals.py` trains a model on sigmoid traces, and `test_event_classification.py` recovers the time of one noiseless synthetic step within a frame (`TestIrreversible.test_times`). Measured 2026-11-08, see Measured accuracy: the shipped models against the annotated sets, the condition route on real annotated traces, and a noise sweep. A noisy synthetic test is on `fix/event-open-points` (`test_times_on_noisy_conditions`). Retraining lysis_H_PI on movies left out of training is measured for 5 of its 10 movies. Missing: the same for lysis_PI_area and NucCond, and a corrected lysis_H_PI (EVT-11). |
| Tests | Partial | By file: `test_event_classification.py` (18), `test_model_event_detection.py` (14), `test_first_detection.py` (11), `test_signal_windowing.py` (8), `test_event_status.py` (7), `test_signals.py` (2), `test_events.py` (1). All 16 CI jobs succeeded on `31240b3e` (run 42474288306), whose code is identical to `ec03c21d`. Not run locally, and coverage not measured. Missing: no test calls `analyze_signals` or `analyze_pair_signals` directly (`detect_events_with_model`, which the first calls, is tested with a stub model). |
| User docs | Done | `signals-and-events.rst`, `detect-an-event-with-conditions.rst`. Spot check only: the R² default (0.5) and the description of a poor fit match the code. A full pass is for `documentation-writer`. |
| Changelog | Done | `[Unreleased]` describes the changes. Checked against the code: side entries, status as a step, poor fits, R² default, frame interval warning, pair process. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Library and process | Each other | Consistent | `analyze_signals` and `SignalAnalysisProcess.process_position` both call `detect_events_with_model`, which maps results by track ID ([Decision-0022](Decision-0022-One-implementation-of-model-event-detection)). `test_process_matches_the_library` compares them. The pair route shares `_predict_events` but builds its signals separately. |
| Status column | Model route vs condition route | Consistent | Every route writes the step from class and time (`write_event_status`, `_finalize_event_status`, [Decision-0021](Decision-0021-Status-is-the-step-from-class-and-time)). |
| Meaning of class 2 | Zenodo datasets | Minor drift | Both routes use 2 for "no usable event time", as the datasets do ([Decision-0020](Decision-0020-Class-2-means-no-usable-event-time)). The text of the Zenodo record still gives the narrower meaning. Deliberate. |
| R² default | Library, GUI, docs | Consistent | 0.5 in `estimate_time`, `r2_slider` and the guide ([Decision-0024](Decision-0024-One-R2-threshold-default)). |
| Padding | Training | Divergent | Training fills after a track with zeros. Inference holds the last value (EVT-2). |
| Long tracks | Training | Minor drift | Inference scans all windows, while training cuts to the first window and relabels later events "no event" (`truncate_training_signals`). The module docstring describes this as intended. |

## Measured accuracy
Measured on 2026-11-08 with the code of `fix/event-open-points`, against the public annotated sets `db-si-NucCondensation` (10 movies) and `db-si-NucPI` (10 movies). A class is the annotation after the rule of [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2). The time error is the predicted minus the annotated time, in frames, for tracks that are annotated and predicted as events. The scripts are in `benchmarks/event_detection` on `fix/event-open-points` ([PR #44](https://github.com/celldetective/celldetective/pull/44)).

**Held-out, from training.** The scores stored with each model (`scores.npy`). The test set is a random split of pooled tracks (`prepare_sets`), so its cells come from the same movies as the training cells.

| Model | Test tracks | Accuracy | Balanced accuracy | Event recall | Event precision | Mean time error |
|---|---|---|---|---|---|---|
| NucCond | 330 | 0.89 | 0.86 | 0.95 | 0.87 | 2.1 |
| lysis_PI_area | 353 | 0.97 | 0.93 | 0.98 | 0.93 | 0.7 |
| lysis_H_PI | No test scores stored | | | | | |

The figure saved with lysis_H_PI gives 0.96 accuracy and 0.94 event recall on its validation data.

**Through the detection route, on every annotated track.** `detect_events_with_model`, reading the columns training would choose (`find_best_signal_match`). These sets probably include the training data, which was not checked, so this is an upper bound for new data.

| Model and set | Tracks | Accuracy | Event recall | Event precision | Event F1 | Median time error | 90th percentile | Mean signed error | Accuracy per movie |
|---|---|---|---|---|---|---|---|---|---|
| NucCond, `db-si-NucCondensation` | 3292 | 0.87 | 0.93 | 0.90 | 0.91 | 1.5 | 4.5 | -0.5 | 0.75 to 0.92 |
| lysis_PI_area, `db-si-NucPI` | 3529 | 0.99 | 0.97 | 0.98 | 0.98 | 0.4 | 1.2 | +0.1 | 0.92 to 1.00 |
| lysis_H_PI, `db-si-NucPI` | 3529 | 0.90 | 0.65 | 0.99 | 0.79 | 0.4 | 1.7 | +0.7 | 0.59 to 0.97 |

lysis_H_PI turns 268 of 784 annotated events into class 2. Its event recall stays between 0.60 and 0.65 with all four combinations of the `mean` and `circle_10_mean` columns, and per movie it runs from 0.95 (January movies) to 0.23. Cause not established (EVT-11).

**Movies left out of training.** lysis_H_PI retrained once per left-out movie on the other 9 movies of `db-si-NucPI`, then applied to the left-out movie through the same route. Training used the same columns, normalization and label as the shipped model, `fit_from_directory` with augmentation factor 2, validation split 0.25, batch 64, up to 300 epochs and a learning rate of 0.001, with the zero padding in force at the time. The run stopped after 5 of the 10 movies (the machine ran short of memory, and the remaining folds were then dropped). lysis_PI_area and NucCond were not retrained, so their accuracy on movies left out of training is not known. The shipped model is scored on the same 5 movies, which it may have been trained on, so the comparison probably favours it.

| lysis_H_PI, 5 movies, 1628 tracks | Accuracy | Event recall | Event precision | Event F1 | Events at t ≤ 5 found (43) | Median time error | 90th percentile | Mean signed error |
|---|---|---|---|---|---|---|---|---|
| Retrained, movie left out | 0.992 | 0.984 | 0.981 | 0.983 | 0.93 | 0.61 | 1.89 | -0.11 |
| Shipped | 0.948 | 0.812 | 0.997 | 0.895 | 0.40 | 0.27 | 1.35 | +0.74 |

Event recall of the retrained models was 0.96 to 1.00 per movie. The shipped times are scored only on the events it finds, which leaves out most early events.

The first attempt at this fold used a learning rate of 0.01, the default of `fit_from_directory` and of the training form (`_settings_event_model_training.py`, `lr_le`). The classifier was good (event recall 1.00), but the time regressor collapsed to one constant value, frame 52.03, for a median time error of 42 frames, with nothing in the run reporting it. Seen on one fold only and not tested further; the five folds at 0.001 all gave varied times.

**Conditions on real traces.** `classify_tracks_from_query` with the irreversible option and the default R² of 0.5, with one Otsu threshold per movie, which needs no annotation.

| Condition and set | Tracks | Accuracy | Event recall | Event precision | Event F1 | Median time error | 90th percentile | Mean signed error |
|---|---|---|---|---|---|---|---|---|
| PI above threshold, `db-si-NucPI` | 3529 | 0.98 | 0.97 | 0.96 | 0.96 | 2.2 | 3.5 | +2.3 |
| Area below threshold, `db-si-NucCondensation` | 3292 | 0.60 | 0.67 | 0.81 | 0.73 | 1.8 | 6.6 | +0.9 |

A threshold at a fixed percentile of each movie did no better: the best event F1 was 0.75 for PI (80th percentile) and 0.76 for area (40th percentile), chosen in hindsight. On PI the condition finds as many events as lysis_PI_area (event recall 0.97 for both) and places them about 2 frames after the annotated onset (EVT-12). On area, 807 of 2115 no-event cells end as class 2, which an absolute area threshold makes likely when nuclei differ in size (an inference, not tested).

**Conditions on synthetic traces.** Share of 300 events found (class 0), by the share of frames flipped at random and the width of the transition (logistic scale, in frames; the 10 to 90% rise is 4.4 times the width), over 100 frames with the default R².

| Frames flipped | Abrupt | Width 2 | Width 5 | Width 10 |
|---|---|---|---|---|
| 0% | 1.00 | 1.00 | 1.00 | 0.75 |
| 2% | 1.00 | 1.00 | 1.00 | 0.54 |
| 5% | 1.00 | 0.97 | 0.86 | 0.30 |
| 10% | 0.76 | 0.66 | 0.37 | 0.08 |
| 20% | 0.03 | 0.03 | 0.01 | 0.00 |
| 30% | 0.00 | 0.00 | 0.00 | 0.00 |

Missed events end as class 1 or class 2. Events that are found keep a usable time: without flips the median error is 0.3, 0.9, 1.8 and 2.5 frames for the four widths, and at most 1 of 300 tracks without an event gets a false event, in any setting.

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| EVT-1 | On long tracks, a model reports the earliest detection across windows, and each track gets one event. Working as decided ([Decision-0035](Decision-0035-Long-tracks-keep-the-earliest-event)): the windows split one series holding a single irreversible event. | A repeated event is reduced to its first occurrence, and one early false detection replaces the real time. | Review in the annotator; use conditions for repeated events. | `predict_events_sliding_window` | None |
| EVT-2 | At inference, a track reads as zeros before its first frame and holds its last value after its last frame. Training fills both sides with zeros. | The tail the network sees differs from training. Measured on simulated early endings (2026-11-08): holding the last value matches uncut tracks, and padding with zeros as in training is far worse. See [Concept-Event-classes-and-status](Concept-Event-classes-and-status). | Check those cells. | `detect_events_with_model`; `interpolate_signals` | None |
| EVT-3 | With no explicit mapping, the first column whose name matches the required signal is used. A warning is logged unless the name matches exactly. | With similar column names, a model can read the wrong measurement. | Map channels explicitly, and read the log. | `_select_model_signals` | None |
| EVT-4 | A model is tied to the signals, frame rate and cell system it was trained on. Only the frame rate is checked, with a warning in the log, and only for models that recorded it. | Applied at another frame rate or to another cell system, it can shift times or miss events, without error. | Retrain or transfer. | `warn_on_frame_interval_mismatch`; inference about use | None |
| EVT-5 | On the condition route, a fit at or below the R² threshold goes to a median check, which makes the cell class 1 (median status 0) or class 2 with no time and status NaN (median 1). | A slow or noisy event is counted as "no event" or left without a time, and leaves the event group. This can bias survival and timing. In the synthetic sweep, 10% of flipped frames lose 24% of abrupt events, and a slow transition (width 10) with 5% loses 70%. | Lower the threshold knowingly, and annotate. | `classify_irreversible_events`, `_fit_event_times`, `_percentile_classes` | None |
| EVT-6 | Class 2 groups cells past the event before they were observed with tracks that could not be resolved. All have time -1 and status NaN ([Decision-0020](Decision-0020-Class-2-means-no-usable-event-time)). Working as decided. | A cell seen positive on every frame, such as one already spread when it enters from the side, is left out of survival and does not count as positive in status plots. A curve of the fraction of positive cells over time is lower than the number of cells seen positive. | On the condition route, read `inst_status_<event>`, which keeps the per-frame result. The model route has no equivalent. | `event_status`, `classify_irreversible_events` | None |
| EVT-11 | The shipped model lysis_H_PI calls about a third of the annotated events of `db-si-NucPI` class 2 (event recall 0.65, 0.23 to 0.95 per movie), against 0.94 on the validation data saved with it. | Cells that die are left out of the event group, with no error, mostly when the event is early. Models retrained on the same annotations do not show it (event recall 0.98 on 5 movies left out of training), so the fault appears to be in the shipped weights, which is an inference: how they were trained is not known. | Prefer lysis_PI_area on similar data, check class 2 cells, or retrain the model. | Measured accuracy | None |
| EVT-12 | On the condition route, a PI threshold places the event about 2 frames after the annotated onset (mean signed error +2.3, Otsu threshold per movie). | Event times are late compared with annotations, by an amount that depends on the threshold. Survival times shift by as much. | Compare with a few annotated cells, and take it into account when comparing with times from a model. | Measured accuracy | None |

## Resolved limitations
| ID | Limitation | Resolved by |
|---|---|---|
| EVT-7 | With the irreversible and unique-state options, `status_<event>` was the raw per-frame condition result, not a step from class and time. | `ec03c21d` on `dev`. See [Decision-0021](Decision-0021-Status-is-the-step-from-class-and-time). |
| EVT-8 | An event at frame 0, or a fitted time `<= 0`, got status 0 at every frame and was dropped from survival. | `ec03c21d` on `dev`. Time 0 is a valid event time, and a transition at or before the first observed frame is class 2. See [Decision-0025](Decision-0025-Time-0-is-a-valid-event-time) and [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2). |
| EVT-9 | With the irreversible option, every cell positive from its first detection got an event at its arrival. | `ec03c21d` on `dev`. Only a cell whose arrival was observed keeps an event, with the time of its first detection, by choice. See [Decision-0027](Decision-0027-Arrival-already-past-the-condition-is-an-event). |
| EVT-10 | The training loader set annotated times `<= 0` to -1 but kept class 0. | `ec03c21d` on `dev`. `cast_signals_into_training_data` makes an event at or before the first observed frame class 2, as inference does. |

## Remaining work
In priority order. The items of [PR #43](https://github.com/celldetective/celldetective/pull/43) that were done are recorded in Decisions 0020 to 0033.

Items marked "On the branch" are implemented on `fix/event-open-points`, off `dev` at `ec03c21d`, at commit `eeae818b` ([PR #44](https://github.com/celldetective/celldetective/pull/44), open on 2026-11-10). The ratings above describe `dev`. Checked locally: all tests outside `tests/gui` pass, except the notebook test, which was not run (run in two parts on 2026-11-10, after memory ran short). Offscreen scripts pass for the viewer and for the population choice of the interactions panel. The new tests of the viewer in `tests/gui` could not be run locally (`pytest-qt` fails to load PyQt5 here). Re-verify this page once the branch is merged.

1. On the branch: padding (EVT-2). Models trained from now on repeat the first and last values of a track, in training and at inference, and record it (`padding` in `config_input.json`). Models without it keep their padding, so the shipped models change only when retrained ([Decision-0037](Decision-0037-Repeat-edge-values-in-training-and-inference)). The effect on accuracy is not measured.
2. On the branch: pair event detection keys pairs by population, and applies a model to one reference and neighbor population: its own by default, or others chosen in the interactions panel ([Decision-0036](Decision-0036-A-pair-model-runs-on-chosen-populations), Accepted).
3. Measured: see Measured accuracy. Still to do: replace lysis_H_PI with a model trained on all 10 movies (EVT-11), measure lysis_PI_area and NucCond on movies left out of training, and test whether the default learning rate of 0.01 makes the time regressor collapse.
4. On the branch: event times shifted in the interactive signal viewer follow [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2) on saving ([Decision-0034](Decision-0034-Viewer-time-shifts-resolve-on-save)).
5. On the branch: `analyze_signals` and `analyze_pair_signals` are called directly in tests, with a stub model.
6. On the branch: the condition route takes its columns from `event_columns`, so a bare `class` writes `t0`.
7. On the branch: `log_pairs.txt` holds the whole run, with warnings and errors. A position whose tables are missing now also gets a log.
8. Resampling series to a model's frame rate, as for pixel size in segmentation, is left for later (EVT-4), as the maintainer asked.

## Related
[Concept-Event-classes-and-status](Concept-Event-classes-and-status), [Annotators and viewers](Feature-Annotators-and-viewers), [Model training](Feature-Model-training), [Tracking](Feature-Tracking), [Population plots](Feature-Population-plots), [Hazard model](Feature-Hazard-model), [Decision-0034](Decision-0034-Viewer-time-shifts-resolve-on-save), [Decision-0035](Decision-0035-Long-tracks-keep-the-earliest-event), [Decision-0036](Decision-0036-A-pair-model-runs-on-chosen-populations), [Decision-0037](Decision-0037-Repeat-edge-values-in-training-and-inference)
