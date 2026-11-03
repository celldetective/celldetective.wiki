| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Divergent |
| Availability | Released: `event_detection_models.py` and `classifier_widget.py` are unchanged since `v1.6.5`. `signals.py`, `detect_events.py` and `signal_windowing.py` carry changes on `dev` that this branch lacks. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/signals.py`, `celldetective/event_detection_models.py`, `celldetective/processes/detect_events.py`, `celldetective/utils/signal_windowing.py`, `celldetective/gui/classifier_widget.py` |

## Summary
Finds whether and when an event happens to each tracked cell, writing `class_<event>`, `t_<event>` and `status_<event>`. There are two routes: a deep learning model reads single-cell traces, or a user-written condition gives a binary signal, with a sigmoid fit for the time. Class 0 means event, 1 no event, 2 otherwise. Users can correct results in the [annotators](Feature-Annotators-and-viewers). The [events guide](https://celldetective.readthedocs.io/en/latest/signals-and-events.html) covers usage.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Both routes read. Long tracks are scanned by `predict_events_sliding_window`. Missing: pair event detection runs in the window's thread (`process_neighborhood`), and no pair model ships (`models/pair_signal_detection` holds only `blank`). |
| Library API | Done | `analyze_signals`, `SignalDetectionModel`, `classify_cells_from_query`, `classify_tracks_from_query`, `interpret_track_classification`. |
| GUI | Done | `ClassifierWidget` (44 tests in `test_classifier_widget.py`), and model choice in the process panel. |
| Validation | Partial | `tests/test_signals.py` trains a model on sigmoid traces. Missing: no accuracy of shipped models against annotated events, and no test of the time estimated from conditions, was found. |
| Tests | Partial | `test_signal_windowing.py` (8). CI run 37377429896 at `a8c6139` succeeded. Not run locally. Missing: `test_signals.py` holds 2 tests, and no test file names `analyze_signals`, `estimate_time`, `classify_irreversible_events` or `classify_transient_events`. |
| User docs | Done | `signals-and-events.rst`, `detect-an-event-with-conditions.rst`. Windowing and `R²` statements match the code. |
| Changelog | Not assessed | Not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Library and GUI | Each other | Divergent | `SignalAnalysisProcess.process_position` is a copy "adapted from analyze_signals". The two index tracks differently, and agree only because `clean_trajectories` sorts them. Fixes must be made twice: `dev` changes both files. |
| Long tracks | Training | Minor drift | Inference scans all windows, while training cuts to the first and relabels later events "no event" (`truncate_training_signals`). The module docstring describes this as intended. |
| Class 2 status | `dev` | Divergent | This branch sets `status` to 2 for class 2. `dev` (`e5ce790`) changes this; see [ANN-1](Feature-Annotators-and-viewers). |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| EVT-1 | On long tracks, a model reports the earliest detection across windows, and each track gets one event. | A repeated event is reduced to its first occurrence, and one early false detection replaces the real time. | Review in the annotator; use conditions for repeated events. | `signal_windowing.py` | None |
| EVT-2 | Before its first frame a track reads as zeros, and after its last frame it holds its last value. | The network sees an artificial step. Suspected: cells appearing mid-movie are predicted less reliably. Not measured. | Check those cells. | `analyze_signals`, signal array filling | None |
| EVT-3 | With no explicit mapping, the first column whose name matches the required signal is used. | With similar column names, a model can read the wrong measurement. | Map channels explicitly. | `analyze_signals`, candidate selection | None |
| EVT-4 | A model is tied to the signals, frame rate and cell system it was trained on, and nothing checks that. | Applied at another frame rate, it can shift times or miss events, without error. | Retrain or transfer. | No such check in `analyze_signals`; inference about use | None |
| EVT-5 | Fits below the `R²` threshold return class 2 and no time. | Slow or noisy events leave the event group, which can bias survival and timing. | Lower the threshold knowingly, and annotate. | `estimate_time` | None |

## Remaining work
1. Bring in the `dev` changes when merging.
2. Unit test `estimate_time` and the irreversible and transient classifiers.
3. Run pair event detection in a process, as the single-cell route does.
4. Merge the library and process routes.

## Related
[Annotators and viewers](Feature-Annotators-and-viewers), [Model training](Feature-Model-training), [Population plots](Feature-Population-plots), [Hazard model](Feature-Hazard-model)
