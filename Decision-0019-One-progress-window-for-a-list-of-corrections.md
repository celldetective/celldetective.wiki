| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-04 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/processes/background_correction.py` (`BackgroundCorrectionProcess`, `_CorrectionStep`), `celldetective/gui/preprocessing_block.py` |

## Context
Submit opened one `ProgressWindow` per correction in the list, where the process panel opens one for the whole batch ([Batch processing](Feature-Batch-processing)).

## Decision
One process runs the whole list in one window. The status names the step, as `[Step 2/3]`, and the top bar shows the progress over the whole list.

## Rationale
From the maintainer: harmonize with a single window, with overall progress rather than a bar that restarts at each step.

## Alternatives
A top bar that restarts at each step: rejected by the maintainer.

## Consequences
- Each step has its own options object, so the options of one cannot reach the next.
- One Cancel stops the whole list, and a failed step stops it too.
- Steps still run one after the other over all positions, where the process panel runs all its steps on a position before the next: a model-free background needs the whole well first ([Decision-0018](Decision-0018-Model-free-background-from-the-whole-well)).
- The top bar weighs each step equally, whatever its duration, and its time estimate covers the current step only.
- The top bar still reads "Total (Wells)", and a later step can still show the background preview of an earlier one: both come from the shared `ProgressWindow`.

See [Preprocessing](Feature-Preprocessing).
