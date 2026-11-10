| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-09 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/utils/signal_windowing.py` (`hold_track_edges`, `PADDING_EDGE`), `celldetective/event_detection_models.py` (`cast_signals_into_training_data`), `celldetective/signals.py` (`detect_events_with_model`, `analyze_pair_signals`) |

## Context
Training filled the frames outside a track with zeros, before and after it. Inference read zeros before a track and held its last value after it (EVT-2). See [Concept-Event-classes-and-status](Concept-Event-classes-and-status), option B.

## Decision
Repeat the first value of a track before it and the last value after it, in training and at inference. New models record `"padding": "edge"` in `config_input.json`. A model without this field keeps zeros before a track and the last value after it, as it was trained for.

## Rationale
The maintainer, 2026-11-09: "we could use the padding sustaining of first and last value both in training and inference". Inference, not stated by the maintainer: a track that starts or ends inside the movie no longer shows an artificial step to or from zero.

Measured on simulated early endings, on 2026-11-08, with the existing models only: holding the last value gives the same accuracy as uncut tracks, and zeros after a track are much worse (NucCond 0.84 against 0.15). Models trained with the new padding have not been measured.

## Alternatives
- Keep the padding of the existing models: no retraining, but training and inference keep differing.
- Zeros at inference, as in training: much worse on the measurements above.
- A channel marking where the cell is present: changes the model input, needs retraining.

## Consequences
Models already trained, including those on Zenodo, behave as before and only gain the new padding when retrained. A model retrained from a pretrained one is trained and recorded with the new padding. Padding to the model length and the time-shift augmentation already repeated edge values.
