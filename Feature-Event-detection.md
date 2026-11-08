| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Divergent |
| Availability | Released in `v1.6.5`. `dev` adds sliding windows for long tracks and one status rule (`utils/event_status.py`, `e5ce790`), not yet released. The planned changes are on branch `feat/event-classes-status`, in [PR #43](https://github.com/celldetective/celldetective/pull/43). |
| Verified at | `e5ce790` on `dev`, 2026-11-07 |
| Code | `celldetective/signals.py`, `celldetective/event_detection_models.py`, `celldetective/processes/detect_events.py`, `celldetective/utils/signal_windowing.py`, `celldetective/utils/event_status.py`, `celldetective/measure.py`, `celldetective/gui/classifier_widget.py` |

## Summary
Finds whether and when an event happens to each tracked cell, writing `class_<event>`, `t_<event>` and `status_<event>`. There are two routes:
- **Model route:** a deep learning model reads single-cell traces.
- **Condition route:** a user-written condition gives a per-frame binary signal, and a step function fit gives the time.

Class 0 means the event was observed, 1 no event, and 2 "already happened before observation, or else". The Zenodo datasets use 2 for left-censored and noisy tracks, so models predict both. The condition route also uses 2 for unresolved cells (EVT-6). Users can correct results in the [annotators](Feature-Annotators-and-viewers). The [events guide](https://celldetective.readthedocs.io/en/latest/signals-and-events.html) covers usage. The planned changes are in [Concept-Event-classes-and-status](Concept-Event-classes-and-status).

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Both routes read. `predict_events_sliding_window` scans long tracks. Missing: pair event detection runs in the window's thread (`process_neighborhood`), and no pair model is in the zoo (`links/zenodo.json` lists `lysis_H_PI`, `lysis_PI_area`, `NucCond`). Edge cases mishandled: EVT-6 to EVT-9. |
| Library API | Done | `analyze_signals`, `SignalDetectionModel`, `classify_cells_from_query`, `classify_tracks_from_query`, `interpret_track_classification`. |
| GUI | Done | `ClassifierWidget` (tests in `tests/gui/test_classifier_widget.py`), and model choice in the process panel. Its R² default (0.75) differs from the library (0.5). |
| Validation | Partial | `tests/test_signals.py` trains a model on sigmoid traces. Missing: no accuracy of shipped models against annotated events, and no check of the times from conditions, was found. |
| Tests | Partial | `test_signal_windowing.py` (8), `test_event_status.py` (4), `test_signals.py` (2), `test_events.py` (1). On `dev` all 16 CI jobs succeeded (run 39024595709). Not run locally. Missing: no test calls `analyze_signals`, `estimate_time`, `classify_irreversible_events`, `classify_transient_events`, `classify_unique_states` or `classify_tracks_from_query`. |
| User docs | Partial | `signals-and-events.rst`, `detect-an-event-with-conditions.rst`. The guide says R² 0.7 and that a failed fit leaves the cell "else" for correction. The code's default is 0.5 (0.75 in the GUI), and a failed fit goes through a median check instead. |
| Changelog | Not assessed | Not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Library and process | Each other | Divergent | `SignalAnalysisProcess.process_position` is a copy "adapted from analyze_signals". The two read the label differently, only the library adds the `"None"` channel, and they map results to tracks differently: by group order in the library, by ID in the process, which gives dropped tracks class 0 at t=0. See [Decision-0022](Decision-0022-One-implementation-of-model-event-detection). |
| Status column | Model route vs condition route | Divergent | The model route and transient events write a step. Irreversible events and unique states leave the raw per-frame condition result (EVT-7). |
| Meaning of class 2 | Zenodo datasets | Divergent | The datasets use 2 for left-censored and noisy tracks; the condition route uses it for failed fits and median-positive cells (EVT-6). Neither is the narrow meaning in the Zenodo text. |
| R² default | Library, GUI, docs | Divergent | 0.5 in `estimate_time`, 0.75 in `r2_slider`, 0.7 in the guide. |
| Padding | Training | Divergent | Training fills after a track with zeros. Inference holds the last value (EVT-2). |
| Long tracks | Training | Minor drift | Inference scans all windows, while training cuts to the first window and relabels later events "no event" (`truncate_training_signals`). The module docstring describes this as intended. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| EVT-1 | On long tracks, a model reports the earliest detection across windows, and each track gets one event. | A repeated event is reduced to its first occurrence, and one early false detection replaces the real time. | Review in the annotator; use conditions for repeated events. | `predict_events_sliding_window` | None |
| EVT-2 | At inference, a track reads as zeros before its first frame and holds its last value after its last frame. Training fills both sides with zeros. | The tail the network sees differs from training. Suspected: cells that disappear mid-movie are predicted less reliably. Not measured. | Check those cells. | `analyze_signals`, `process_position`; `cast_signals_into_training_data`, `interpolate_signals` | None |
| EVT-3 | With no explicit mapping, the first column whose name matches the required signal is used. | With similar column names, a model can read the wrong measurement. | Map channels explicitly. | `analyze_signals`, candidate selection | None |
| EVT-4 | A model is tied to the signals, frame rate and cell system it was trained on, and nothing checks that. | Applied at another frame rate, it can shift times or miss events, without error. | Retrain or transfer. | No such check in `analyze_signals`; inference about use | None |
| EVT-5 | On the condition route, a fit below the R² threshold goes to a median check, which makes the cell class 1 (median status 0) or class 2 (median 1). | A slow or noisy event is counted as "no event" or "already happened", and leaves the event group. Class 2 now gives status 1 at every frame. This can bias survival and timing. | Lower the threshold knowingly, and annotate. | `classify_irreversible_events`, `estimate_time`, `classify_unique_states` | None |
| EVT-6 | On the condition route, class 2 means "already happened", "fit failed" or "positive most of the time". | Cells that could not be resolved are mixed with left-censored ones and dropped from survival. | Annotate class 2 cells. | `estimate_time`, `classify_unique_states` | None |
| EVT-7 | With the irreversible and unique-state options, `status_<event>` is the raw per-frame condition result, not a step from class and time. | Status-based plots differ between routes, and the status can flicker for a class 0 cell. | Rebuild status in the annotator. | `classify_irreversible_events`, `ClassifierWidget.submit_classification` | None |
| EVT-8 | An event at frame 0, or a fitted time `<= 0`, gets status 0 at every frame and is dropped from survival. | Cells that changed at the start of the movie disappear from survival without a warning. | Annotate them as class 2. | `event_status` (`t0 > 0`), `switch_to_events`, `estimate_time` (no lower bound) | None |
| EVT-9 | With the irreversible option, a cell positive from its first detection gets an event at its arrival, because status is set to 0 up to `t_firstdetection`. | Cells already past the event when they enter the field appear as events. From first detection as origin, their duration is about 0 and they are dropped from survival. | Annotate them as class 2. | `classify_irreversible_events` | None |
| EVT-10 | The training loader sets annotated times `<= 0` to -1 but keeps class 0. | These examples teach the time regression an event with no time. | Annotate such cells as class 2. | `cast_signals_into_training_data` | None |

## Remaining work
Items 1 to 5, 7, 8 and 9 are implemented on branch `feat/event-classes-status`, off `dev` at `e5ce790`, proposed for merge into `dev`. That work is not assessed on this page, which describes `dev`. Unit tests were added. The GUI tests could not run locally, because PyQt5 fails to load in the test environment. Re-verify this page once the branch is merged.

1. Done on the branch: class 2 as "no usable event time", with time -1 and status NaN ([Decision-0020](Decision-0020-Class-2-means-no-usable-event-time), [Decision-0028](Decision-0028-Class-2-has-no-event-time)); status as a step ([Decision-0021](Decision-0021-Status-is-the-step-from-class-and-time)); transitions at the first observed frame ([Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2)); R² default ([Decision-0024](Decision-0024-One-R2-threshold-default)); time 0 as a valid event time ([Decision-0025](Decision-0025-Time-0-is-a-valid-event-time)). Addresses EVT-5 to EVT-10.
2. Done on the branch: one implementation of model detection ([Decision-0022](Decision-0022-One-implementation-of-model-event-detection)). The pair route shares its prediction step and maps results by key, but still builds its signals separately.
3. Done on the branch: unit tests for `estimate_time`, the irreversible, transient and unique-state classifiers, the library against the process, and the first detection.
4. Done on the branch: pair event detection runs in a process (`PairSignalAnalysisProcess`), and the pair table now gets its status column.
5. Done on the branch, as a warning only (EVT-4): annotation exports record `frame_to_min`, training stores it in the model config, and detection warns when the experiment's frame interval differs, or when only some of the model's signals match by name. Resampling series to a model's frame rate, as for pixel size in segmentation, is left for later.
6. Open: padding (EVT-2) and repeated events (EVT-1). Options are in [Concept-Event-classes-and-status](Concept-Event-classes-and-status).
7. Done on the branch: the guide's R² value and its description of failed fits. A full docs pass is for `documentation-writer`.
8. Done on the branch: Decision-0023 applies on every route, through `resolve_unobserved_events`.
9. Done on the branch: the unused `measure.write_first_detection_class` is removed. `tracking.write_first_detection_class` is the only one.
10. Open, found in review of the branch: pair event detection groups pairs by position and track IDs only, not by the populations. Two population combinations with the same IDs would share one signal and one prediction. Fixing it means changing how the pair signals are built.
11. Open, found in review of the branch: shifting event times in the interactive signal viewer does not apply [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2). Applying it on each key press would lose class 0 when a time is moved past the first frame and back, so it needs a choice on the interaction.
12. Open, found in review of the branch: the condition route names the time column with `class_attr.replace("class", "t")`, so a bare `class` gives `t` where every other route writes `t0` (`event_columns`). Aligning it renames an output column.
13. Open, found in review of the branch: `log_pairs.txt` gets only the header lines of a pair run, not the warnings of the analysis.
14. Done on the branch: a change at an observed arrival is an event with the time of the first detection ([Decision-0027](Decision-0027-Arrival-already-past-the-condition-is-an-event)), and survival leaves out a cell whose reference event was not observed ([Decision-0029](Decision-0029-Survival-needs-an-observed-reference)).
15. Done on the branch: `measure_annotator` only fills a missing `status_firstdetection` from the time, and no longer recomputes the class without the edge check.
16. Done on the branch: the audit of Decisions 0020 to 0029, settled by the maintainer, see [Concept-Event-classes-and-status](Concept-Event-classes-and-status).

## Related
[Concept-Event-classes-and-status](Concept-Event-classes-and-status), [Annotators and viewers](Feature-Annotators-and-viewers), [Model training](Feature-Model-training), [Tracking](Feature-Tracking), [Population plots](Feature-Population-plots), [Hazard model](Feature-Hazard-model)
