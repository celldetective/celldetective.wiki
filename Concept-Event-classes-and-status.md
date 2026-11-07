| Field | Value |
|---|---|
| Type | Concept |
| Status | Accepted |
| Updated | 2026-11-07 |
| Verified at | `e5ce790` on `dev`, 2026-11-07 |

This page brings together what was found when [Event detection](Feature-Event-detection) was checked against `dev`, and what the maintainer decided in an interview on 2026-11-07. The choices made are recorded in Decisions 0020 to 0025, accepted by the maintainer on 2026-11-07 and implemented on branch `feat/event-classes-status`. The two model-route items at the end are agreed for this round, but how to fix them is still open.

## Problem
A biologist reads `class_<event>`, `t_<event>` and `status_<event>` the same way whichever route produced them. On `dev`, they don't mean the same thing:

| Column | Model route | Condition route | Evidence |
|---|---|---|---|
| Class 2 | Event before observation, or a noisy track, as in the training annotations | Event before observation, or a failed fit, or "positive most of the time" | `estimate_time`, `classify_unique_states`, `ELSE` in `signal_windowing.py` |
| Status | Step from class and time | Raw per-frame condition result (irreversible event, unique state) or a smoothed step (transient event) | `write_event_status`, `classify_irreversible_events`, `classify_transient_events` |
| Time `<= 0` | Status 0 at every frame | Negative times allowed | `event_status` (`t0 > 0`), `estimate_time` |
| Cell positive when it appears | As predicted | Fitted as an event at arrival | `classify_irreversible_events` sets status 0 up to `t_firstdetection` |
| R² default | N/A | 0.5 library, 0.75 GUI, 0.7 in the docs | `estimate_time`, `r2_slider`, `detect-an-event-with-conditions.rst` |

Survival (`switch_to_events`) drops class 2 and any event with `t <= 0` without a warning. Since `e5ce790`, a failed fit reads as "already happened" in the status.

## Constraints
- The signal datasets and models on Zenodo encode three classes, 0, 1 and 2, The record describes 2 as "already occurred prior to observation", but the maintainer states that the annotations also put noisy tracks in class 2, as the annotator's "Left-censored/Else" button allows. The maintainer asked not to make them obsolete. Retraining is acceptable if it is worth it.
- Tables already in users' experiments hold the old encodings ([ANN-1](Feature-Annotators-and-viewers) is the same problem for class 2 status).
- Biologists classify in the GUI (`ClassifierWidget`) and correct in the annotators, so a new class must show up in both.

## Decided
- [Decision-0020](Decision-0020-Class-2-means-no-usable-event-time): class 2 means "no usable event time" (before observation, or unusable track), as in the datasets. No class 3. Status NaN for class 2 unless its time is set.
- [Decision-0021](Decision-0021-Status-is-the-step-from-class-and-time): status is always the step. Raw values go to `inst_status_`.
- [Decision-0022](Decision-0022-One-implementation-of-model-event-detection): one implementation for the library and the process.
- [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2): a transition at or before the first observed frame makes the cell class 2. The cell's origin is left to `class_firstdetection`.
- [Decision-0024](Decision-0024-One-R2-threshold-default): R² default of 0.5 everywhere.
- [Decision-0025](Decision-0025-Time-0-is-a-valid-event-time): time 0 is a valid event time; the first detection keeps the detection frame minus 1.

## Model route: padding (EVT-2)
Checked on `dev`: training (`cast_signals_into_training_data`, then `interpolate_signals` with `fill_value=(0.0, 0.0)`) fills frames outside a track with zeros, before and after it. Inference (`analyze_signals`, `process_position`) fills with zeros before a track and with the last value after it. So the tail of a track a model sees at inference differs from what it saw in training.

### Option A: make inference pad like training
Zeros after the track too. This needs no retraining and matches the models already trained. The model would still see an artificial drop at the end of every track that ends before the movie does.

### Option B: hold the edge values in both, and retrain
Repeat the first value before the track and the last value after it, in training and in inference. This removes the artificial steps, but the Zenodo models would have to be retrained to use it. Old models would need to keep zero padding, which means recording the padding in `config_input.json`.

### Option C: a mask channel
Pass a "cell present" channel. This changes the model input and needs retraining. It is the most correct option and the most expensive.

**Recommendation:** first measure how well the shipped models do with each kind of padding, on cells that appear or disappear mid-movie. Then make inference match training (A) now, and record the padding in the model config so that B can come later without breaking old models.

## Model route: repeated events (EVT-1)
`predict_events_sliding_window` keeps the earliest event across windows, and each track gets one event. The maintainer wants each window's detections kept as well.

### Option A: an extra column
Keep `t_<event>` as the earliest event, and add a column such as `t_<event>_all` listing every distinct time detected. Detections from overlapping windows are merged when their times agree within a tolerance. Existing tables and plots don't change.

### Option B: one row per event
This changes the table schema ([Table schema](Feature-Table-schema)) and every reader. It is not recommended.

**Recommendation:** A. Training still cuts tracks to the first window (`truncate_training_signals`), so a model has never learned "a second event after a first one". The extra times should be labelled as candidates, not as validated events.

## Open questions
- Should survival log how many cells it leaves out per class? Answered: yes, done on the branch.
- A model trained at another frame rate (EVT-4): answered by the maintainer, a warning only for now ("later we could imagine standardizing timeseries to a target framerate like we do with pixel size on segmentation, but not now").
- Padding: which option, after measuring. Maintainer, after that measurement.
- Repeated events: the column name, and the tolerance for merging detections from overlapping windows. Maintainer.
- Were the Zenodo annotations labelled by the narrow definition of class 2? Answered by the maintainer: no, class 2 holds both left-censored and noisy tracks. [Decision-0020](Decision-0020-Class-2-means-no-usable-event-time) was revised accordingly.

## Related
[Event detection](Feature-Event-detection), [Annotators and viewers](Feature-Annotators-and-viewers), [Model training](Feature-Model-training), [Tracking](Feature-Tracking), [Population plots](Feature-Population-plots)
