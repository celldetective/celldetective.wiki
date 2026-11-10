| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-09 |
| Rationale source | Stated by maintainer (deployment on other populations); default accepted by maintainer on 2026-11-10; Reconstructed (keying) |
| Code | `celldetective/signals.py` (`analyze_pair_signals`, `analyze_pair_signals_at_position`, `_pairs_read_by_model`), `celldetective/gui/interactions_block.py` (`chosen_pair_population`) |

## Context
Pair event detection grouped pairs by position and track IDs only. Two population combinations holding the same IDs shared one signal and one prediction. A pair model's config records `reference_population` and `neighbor_population`, and `analyze_pair_signals_at_position` gives it the tables of those populations only.

## Decision
Pairs are keyed by population as well. A run applies a model to one reference and one neighbor population and reads their tables. By default these are the populations recorded with the model. The user can choose others, in the interactions panel or with the `reference_population` and `neighbor_population` arguments, and a warning then asks to check that the time series look similar. Pairs of other combinations keep what they had, or get no class (NaN) and time -1. A model that does not record its populations is applied to every combination unless populations are given, with a warning.

## Rationale
The maintainer, 2026-11-09: "we could deploy a pair model on other data for other populations if timeseries look similar". Inference, not stated by the maintainer: without one combination per run, the `reference_` and `neighbor_` signals of another combination would be read from the tables of other cells that happen to share the IDs, so a prediction there means nothing.

## Alternatives
- Apply a model only to the populations it records: the first version of this decision, dropped because it prevents deploying a model on other populations.
- Key by population but still predict every combination in one run: it reads the wrong tables as soon as a model reads a `reference_` or `neighbor_` signal.

## Consequences
Rerunning a model on a table holding several combinations no longer overwrites the other combinations. To cover several combinations, run the detection once for each. Results for the same label go to the same columns, on the rows of each combination. Whether a model carries over to other populations is for the user to judge, and is not measured.
