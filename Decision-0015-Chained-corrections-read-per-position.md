| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-03 |
| Rationale source | Mixed |
| Code | `celldetective/preprocessing.py` (`first_step_outputs`, `_position_stack`), `celldetective/gui/preprocessing_block.py`, `celldetective/processes/background_correction.py` |

## Context
Steps after the first in a list of corrections found their input with a prefix. A prefix can select a stale stack left by an earlier run, and a model-free step estimated its background from every position of the well, including stacks that this run had not processed.

## Decision
The steps after the first read, for each position, the stack the first step writes. The GUI computes this mapping before the first step runs (`source_stacks`). A position without such a stack is skipped with a warning.

## Rationale
From the maintainer: use the processed stack from the previous step for the same position. The mapping is computed in advance because, once written, the new stacks can themselves match an empty movie prefix (an implementation reason, inferred from the code).

A model-free step in a chain estimates its background by pooling the positions selected for the run, all freshly processed, rather than from the one position being corrected. This is an implementation choice and was not stated by the maintainer. Pooling is what fills the pixels under static cells ([PRE-6](Feature-Preprocessing)), which a single position cannot do.

## Alternatives
- A longer prefix (`Corrected_` plus the configured prefix): still selects stale stacks of other positions, and was the first version on this branch.
- A background estimated strictly per position: not chosen, for the reason above. To be confirmed by the maintainer.

## Consequences
- Stale stacks can no longer enter a chain, unless the first step leaves one in place for a position it did not rewrite. That case was not tested.
- Selecting few positions leaves a chained model-free step with fewer positions to pool ([PRE-20](Feature-Preprocessing)).
- The library functions take `source_stacks` as an optional argument, and keep the prefix without it.

See [Preprocessing](Feature-Preprocessing).
