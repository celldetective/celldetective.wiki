| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-04 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/preprocessing.py` (`correct_background_model_free`, `_well_background_stacks`, `_estimate_well_background`) |

## Context
The model-free correction estimates a background and applies it to the images. In a chain of corrections on this branch, a model-free step had come to pool only the positions selected for the run ([Decision-0015](Decision-0015-Chained-corrections-read-per-position)).

## Decision
The background is computed once per well, from all the positions of the well, and then applied to correct the images. This holds in a chain too, and whichever positions are selected for correction.

## Rationale
From the maintainer: the model-free step needs to loop over all positions first to build a background, by design. This background can then be applied to correct all images, and should only be computed once per well.

## Alternatives
- Pooling only the positions selected for the run: rejected by the maintainer.
- A background per position: rejected by the maintainer.

## Consequences
- Selecting one position still uses the whole well, so the estimate costs as much as for the full well.
- In a chain, a position the first step did not process has no stack of that step, so its movie is read instead, with a warning. Reading the movie is an implementation choice, not stated by the maintainer. Its scale can differ from the processed stacks ([PRE-22](Feature-Preprocessing)).

See [Preprocessing](Feature-Preprocessing).
