| Field | Value |
|---|---|
| Type | Concept |
| Status | Accepted |
| Updated | 2026-11-09 |
| Verified at | `e5ce790` on `dev`, 2026-11-07 |

This page brings together what was found when [Event detection](Feature-Event-detection) was checked against `dev` at `e5ce790`, and what the maintainer decided in an interview on 2026-11-07. The choices made are recorded in Decisions 0020 to 0033, accepted by the maintainer and implemented on `dev` since 2026-11-08 ([PR #43](https://github.com/celldetective/celldetective/pull/43), merge commit `ec03c21d`). "Rules in force" gives the current result; the Decision pages give the reasons. Of the two model-route items at the end, repeated events are settled ([Decision-0035](Decision-0035-Long-tracks-keep-the-earliest-event)) and so is padding ([Decision-0037](Decision-0037-Repeat-edge-values-in-training-and-inference)).

## Rules in force
Checked on 2026-11-08 against `31240b3e`, whose code is identical to `dev` at the merge commit `ec03c21d`. Event times are frames of the movie, and each is the onset of its event. The tables do not record any delay before the movie started.

| Situation | Class | Time | Status | Survival from first detection |
|---|---|---|---|---|
| Not past the condition on any observed frame | 1 | -1 | 0 | censored at the end of the track, if the arrival was observed |
| Change seen after the first observed frame | 0 | fitted onset | step | counted, if the arrival was observed |
| Past the condition on its first observed frame, arrival observed | 0 | `t_firstdetection` | step | counted, duration 0 ([0027](Decision-0027-Arrival-already-past-the-condition-is-an-event)) |
| Past the condition on its first observed frame, arrival not observed (first frame of the movie, or entering from the side) | 2 | -1 | NaN | left out ([0023](Decision-0023-Transition-at-first-observed-frame-is-class-2), [0028](Decision-0028-Class-2-has-no-event-time)) |
| Could not be resolved | 2 | -1 | NaN | left out ([0020](Decision-0020-Class-2-means-no-usable-event-time)) |
| Arrival not observed, change seen later | 0 | fitted onset | step | left out, its time stays in the table ([0029](Decision-0029-Survival-needs-an-observed-reference)) |
| Positive unique state | 2 | -1 | NaN | left out ([0030](Decision-0030-A-unique-state-has-no-event-time)) |

The first detection is observed (class 0, the detection frame minus 1) for a cell that appears after the first frame, away from the edge. It is class 2 with time -1 for a cell present on the first frame or first seen within `edge_threshold` of the border ([0031](Decision-0031-A-cell-entering-from-the-side-has-no-first-detection-time)).

Survival from the start of the movie counts every cell from frame 0, except those first seen near the border after the first frame ([0032](Decision-0032-Survival-from-the-movie-start-leaves-out-side-entries)).

## Problem
A biologist reads `class_<event>`, `t_<event>` and `status_<event>` the same way whichever route produced them. On `dev` at `e5ce790`, before these decisions, they didn't mean the same thing:

| Column | Model route | Condition route | Evidence |
|---|---|---|---|
| Class 2 | Event before observation, or a noisy track, as in the training annotations | Event before observation, or a failed fit, or "positive most of the time" | `estimate_time`, `classify_unique_states`, `ELSE` in `signal_windowing.py` |
| Status | Step from class and time | Raw per-frame condition result (irreversible event, unique state) or a smoothed step (transient event) | `write_event_status`, `classify_irreversible_events`, `classify_transient_events` |
| Time `<= 0` | Status 0 at every frame | Negative times allowed | `event_status` (`t0 > 0`), `estimate_time` |
| Cell positive when it appears | As predicted | Fitted as an event at arrival | `classify_irreversible_events` sets status 0 up to `t_firstdetection` |
| R² default | N/A | 0.5 library, 0.75 GUI, 0.7 in the docs | `estimate_time`, `r2_slider`, `detect-an-event-with-conditions.rst` |

At that commit, survival (`switch_to_events`) dropped class 2 and any event with `t <= 0` without a warning, and a failed fit read as "already happened" in the status.

## Constraints
- The signal datasets and models on Zenodo encode three classes, 0, 1 and 2, The record describes 2 as "already occurred prior to observation", but the maintainer states that the annotations also put noisy tracks in class 2, as the annotator's "Left-censored/Else" button allows. The maintainer asked not to make them obsolete. Retraining is acceptable if it is worth it.
- Tables already in users' experiments hold the old encodings ([ANN-1](Feature-Annotators-and-viewers) is the same problem for class 2 status).
- Biologists classify in the GUI (`ClassifierWidget`) and correct in the annotators, so a new class must show up in both.

## Decided
- [Decision-0020](Decision-0020-Class-2-means-no-usable-event-time): class 2 means "no usable event time" (before observation, or unusable track), as in the datasets. No class 3. Status NaN for class 2, amended by Decision-0028.
- [Decision-0021](Decision-0021-Status-is-the-step-from-class-and-time): status is always the step. Raw values go to `inst_status_`.
- [Decision-0022](Decision-0022-One-implementation-of-model-event-detection): one implementation for the library and the process.
- [Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2): a transition at or before the first observed frame makes the cell class 2, when the arrival was not observed.
- [Decision-0024](Decision-0024-One-R2-threshold-default): R² default of 0.5 everywhere.
- [Decision-0025](Decision-0025-Time-0-is-a-valid-event-time): time 0 is a valid event time; the first detection keeps the detection frame minus 1.
- [Decision-0027](Decision-0027-Arrival-already-past-the-condition-is-an-event): a change at an observed arrival is an event with the time of the first detection.
- [Decision-0028](Decision-0028-Class-2-has-no-event-time): the time column only holds onsets, so class 2 has time -1.
- [Decision-0029](Decision-0029-Survival-needs-an-observed-reference): survival needs an observed reference event.
- [Decision-0026](Decision-0026-Faster-than-a-frame-is-a-fast-event): superseded by 0027 and 0029.
- [Decision-0030](Decision-0030-A-unique-state-has-no-event-time): a unique state has no event time.
- [Decision-0031](Decision-0031-A-cell-entering-from-the-side-has-no-first-detection-time): a cell entering from the side has no first detection time.
- [Decision-0032](Decision-0032-Survival-from-the-movie-start-leaves-out-side-entries): survival from the start of the movie leaves those cells out.
- [Decision-0033](Decision-0033-New-event-classes-are-not-prefilled-as-events): new classes are not prefilled as events.

## Model route: padding (EVT-2)
Checked on `dev` at `e5ce790`: training (`cast_signals_into_training_data`, then `interpolate_signals` with `fill_value=(0.0, 0.0)`) fills frames outside a track with zeros, before and after it. Inference (`analyze_signals`, `process_position`) fills with zeros before a track and with the last value after it. So the tail of a track a model sees at inference differs from what it saw in training.

### Option A: make inference pad like training
Zeros after the track too. This needs no retraining and matches the models already trained. The model would still see an artificial drop at the end of every track that ends before the movie does.

### Option B: hold the edge values in both, and retrain
Repeat the first value before the track and the last value after it, in training and in inference. This removes the artificial steps, but the Zenodo models would have to be retrained to use it. Old models would need to keep zero padding, which means recording the padding in `config_input.json`.

### Option C: a mask channel
Pass a "cell present" channel. This changes the model input and needs retraining. It is the most correct option and the most expensive.

### Measurement (2026-11-08)
The tracks of the annotated Zenodo sets all reach the last frame of their movie, so cells that disappear early were simulated: each track was cut at a random frame, after its annotated event and at least 5 frames before the end of the movie, and the frames after it were filled with zeros (as in training) or the last value (as inference does today). Models and sets: NucCond on `db-si-NucCondensation` (`area`), lysis_PI_area on `db-si-NucPI` (`dead_nuclei_channel_mean`, `area`). With the `circle_10` measurement instead, lysis_PI_area gives the same picture.

| Model | Tracks | Class accuracy | Event recall | Median time error (frames) |
|---|---|---|---|---|
| NucCond, uncut | 3292 | 0.85 | 0.92 | 1.5 |
| NucCond, cut, last value held | 3168 | 0.84 | 0.93 | 1.4 |
| NucCond, cut, zeros | 3168 | 0.15 | 0.37 | 3.4 |
| lysis_PI_area, uncut | 3529 | 0.98 | 0.96 | 0.4 |
| lysis_PI_area, cut, last value held | 3443 | 0.98 | 0.97 | 0.5 |
| lysis_PI_area, cut, zeros | 3443 | 0.97 | 0.89 | 1.2 |

Limits of this measurement: the endings are simulated, the channels were taken by name, and these sets are probably what the models were trained on (not checked), so the numbers compare the paddings and are not a held-out accuracy.

**Recommendation (changed after this measurement):** keep holding the last value at inference, with no code change, and do not apply option A. In training every track reaches the end of its movie, so zeros only appear past the movie, and a model reads an earlier drop to zero as a change of the cell. The maintainer chose option B on 2026-11-09 instead: repeat the edge values in training and inference ([Decision-0037](Decision-0037-Repeat-edge-values-in-training-and-inference)).

## Model route: repeated events (EVT-1)
`predict_events_sliding_window` keeps the earliest event across windows, and each track gets one event. Keeping each window's detections as well was considered.

### Option A: an extra column
Keep `t_<event>` as the earliest event, and add a column such as `t_<event>_all` listing every distinct time detected. Detections from overlapping windows are merged when their times agree within a tolerance. Existing tables and plots don't change.

### Option B: one row per event
This changes the table schema ([Table schema](Feature-Table-schema)) and every reader. It is not recommended.

**Decided by the maintainer:** neither option. Only the earliest event is kept ([Decision-0035](Decision-0035-Long-tracks-keep-the-earliest-event)), since the windows partition a single time series to find a single, irreversible event.

## Consistency audit
Decisions 0020 to 0029 were checked against each other and the branch on 2026-11-08. The maintainer settled each point:

1. Unique states have no event time: [Decision-0030](Decision-0030-A-unique-state-has-no-event-time).
2. A cell entering from the side has no first detection time: [Decision-0031](Decision-0031-A-cell-entering-from-the-side-has-no-first-detection-time). `status_firstdetection` stays a presence flag, the one status in class 2 that is not empty.
3. Survival from the start of the movie leaves out cells entering from the side: [Decision-0032](Decision-0032-Survival-from-the-movie-start-leaves-out-side-entries).
4. [Decision-0027](Decision-0027-Arrival-already-past-the-condition-is-an-event) stays limited to the first detection, while [Decision-0029](Decision-0029-Survival-needs-an-observed-reference) applies to any reference. Extending 0027 would need a stored link between events.
5. The three conventions for an onset stay, and are documented in the user guide. The first detection is the last frame without the cell, a fitted time falls between two frames, and a transient onset is the first positive frame. A cell that changes as it appears has a duration of 0, and the next possible values are about 1.5 frames for a fit and 2 for a transient.
6. The annotators no longer write an invented event time: [Decision-0033](Decision-0033-New-event-classes-are-not-prefilled-as-events).
7. Class 2 stays one class. A cell positive from the start and a track that could not be resolved differ only in `inst_status_<event>`.

## Open questions
- Should survival log how many cells it leaves out per class? Answered: yes, done in [PR #43](https://github.com/celldetective/celldetective/pull/43).
- A model trained at another frame rate (EVT-4): answered by the maintainer, a warning only for now ("later we could imagine standardizing timeseries to a target framerate like we do with pixel size on segmentation, but not now").
- Padding: decided, [Decision-0037](Decision-0037-Repeat-edge-values-in-training-and-inference).
- Repeated events: answered by the maintainer, only the earliest event is kept ([Decision-0035](Decision-0035-Long-tracks-keep-the-earliest-event)).
- Were the Zenodo annotations labelled by the narrow definition of class 2? Answered by the maintainer: no, class 2 holds both left-censored and noisy tracks. [Decision-0020](Decision-0020-Class-2-means-no-usable-event-time) was revised accordingly.

## Related
[Event detection](Feature-Event-detection), [Annotators and viewers](Feature-Annotators-and-viewers), [Model training](Feature-Model-training), [Tracking](Feature-Tracking), [Population plots](Feature-Population-plots)
