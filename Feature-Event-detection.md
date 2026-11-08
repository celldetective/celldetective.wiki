| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Divergent |
| Availability | Released in `v1.6.5`. `dev` adds sliding windows for long tracks, one status rule, and since `ec03c21d` the changes of [PR #43](https://github.com/celldetective/celldetective/pull/43). None of these is released yet. |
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
| Core behaviour | Partial | Both routes read, single cells and pairs. `predict_events_sliding_window` scans long tracks. Pair detection runs in a process (`PairSignalAnalysisProcess`, started from `interactions_block.py`). Missing: no pair model is listed in `celldetective/links/zenodo.json`, and the open items of Remaining work (EVT-1, EVT-2, pairs across populations, time shifts in the viewer). |
| Library API | Done | `analyze_signals`, `analyze_pair_signals`, `detect_events_with_model`, `SignalDetectionModel`, `classify_cells_from_query`, `classify_tracks_from_query`, `interpret_track_classification`. |
| GUI | Done | `ClassifierWidget`, with the R² slider at 0.5, and model choice in the process panel. Tests exist in `tests/gui/test_classifier_widget.py` (44). |
| Validation | Partial | `tests/test_signals.py` trains a model on sigmoid traces, and `test_event_classification.py` recovers the time of one noiseless synthetic step within a frame (`TestIrreversible.test_times`). Missing: no accuracy of the shipped models against annotated events, and no check of times from conditions on noisy or real traces, was found. |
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

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| EVT-1 | On long tracks, a model reports the earliest detection across windows, and each track gets one event. | A repeated event is reduced to its first occurrence, and one early false detection replaces the real time. | Review in the annotator; use conditions for repeated events. | `predict_events_sliding_window` | None |
| EVT-2 | At inference, a track reads as zeros before its first frame and holds its last value after its last frame. Training fills both sides with zeros. | The tail the network sees differs from training. Suspected: cells that disappear mid-movie are predicted less reliably. Not measured. | Check those cells. | `detect_events_with_model`; `interpolate_signals` | None |
| EVT-3 | With no explicit mapping, the first column whose name matches the required signal is used. A warning is logged unless the name matches exactly. | With similar column names, a model can read the wrong measurement. | Map channels explicitly, and read the log. | `_select_model_signals` | None |
| EVT-4 | A model is tied to the signals, frame rate and cell system it was trained on. Only the frame rate is checked, with a warning in the log, and only for models that recorded it. | Applied at another frame rate or to another cell system, it can shift times or miss events, without error. | Retrain or transfer. | `warn_on_frame_interval_mismatch`; inference about use | None |
| EVT-5 | On the condition route, a fit at or below the R² threshold goes to a median check, which makes the cell class 1 (median status 0) or class 2 with no time and status NaN (median 1). | A slow or noisy event is counted as "no event" or left without a time, and leaves the event group. This can bias survival and timing. | Lower the threshold knowingly, and annotate. | `classify_irreversible_events`, `_fit_event_times`, `_percentile_classes` | None |
| EVT-6 | Class 2 groups cells past the event before they were observed with tracks that could not be resolved. All have time -1 and status NaN ([Decision-0020](Decision-0020-Class-2-means-no-usable-event-time)). Working as decided. | A cell seen positive on every frame, such as one already spread when it enters from the side, is left out of survival and does not count as positive in status plots. A curve of the fraction of positive cells over time is lower than the number of cells seen positive. | On the condition route, read `inst_status_<event>`, which keeps the per-frame result. The model route has no equivalent. | `event_status`, `classify_irreversible_events` | None |

## Resolved limitations
| ID | Limitation | Resolved by |
|---|---|---|
| EVT-7 | With the irreversible and unique-state options, `status_<event>` was the raw per-frame condition result, not a step from class and time. | `ec03c21d` on `dev`. See [Decision-0021](Decision-0021-Status-is-the-step-from-class-and-time). |
| EVT-8 | An event at frame 0, or a fitted time `<= 0`, got status 0 at every frame and was dropped from survival. | `ec03c21d` on `dev`. Time 0 is a valid event time, and a transition at or before the first observed frame is class 2. See [Decision-0025](Decision-0025-Time-0-is-a-valid-event-time) and [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2). |
| EVT-9 | With the irreversible option, every cell positive from its first detection got an event at its arrival. | `ec03c21d` on `dev`. Only a cell whose arrival was observed keeps an event, with the time of its first detection, by choice. See [Decision-0027](Decision-0027-Arrival-already-past-the-condition-is-an-event). |
| EVT-10 | The training loader set annotated times `<= 0` to -1 but kept class 0. | `ec03c21d` on `dev`. `cast_signals_into_training_data` makes an event at or before the first observed frame class 2, as inference does. |

## Remaining work
In priority order. The items of [PR #43](https://github.com/celldetective/celldetective/pull/43) that were done are recorded in Decisions 0020 to 0033.

1. Padding (EVT-2) and repeated events (EVT-1): options are in [Concept-Event-classes-and-status](Concept-Event-classes-and-status). Both need the maintainer's choice, padding after measuring.
2. Pair event detection groups pairs by position and track IDs only, not by the populations (`pair_groupby_cols` in `analyze_pair_signals`). Two population combinations with the same IDs would share one signal and one prediction. Fixing it means changing how the pair signals are built.
3. Measure the accuracy of the shipped models against annotated events, and check times from conditions on noisy or real traces.
4. Shifting event times in the interactive signal viewer does not apply [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2) (`shift_selected_times`). Applying it on each key press would lose class 0 when a time is moved past the first frame and back, so it needs a choice on the interaction.
5. Call `analyze_signals` and `analyze_pair_signals` directly in a test.
6. The condition route names the time column with `class_attr.replace("class", "t")`, so a bare `class` gives `t` where every other route writes `t0` (`event_columns`). Aligning it renames an output column.
7. `log_pairs.txt` gets only the header lines of a pair run, not the warnings of the analysis (`PairSignalAnalysisProcess`).
8. Resampling series to a model's frame rate, as for pixel size in segmentation, is left for later (EVT-4).

## Related
[Concept-Event-classes-and-status](Concept-Event-classes-and-status), [Annotators and viewers](Feature-Annotators-and-viewers), [Model training](Feature-Model-training), [Tracking](Feature-Tracking), [Population plots](Feature-Population-plots), [Hazard model](Feature-Hazard-model)
