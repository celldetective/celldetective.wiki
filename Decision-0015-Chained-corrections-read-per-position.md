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

A model-free step in a chain first estimated its background by pooling the positions selected for the run. The maintainer corrected this: see [Decision-0018](Decision-0018-Model-free-background-from-the-whole-well).

## Alternatives
- A longer prefix (`Corrected_` plus the configured prefix): still selects stale stacks of other positions, and was the first version on this branch.
- A background estimated strictly per position: rejected by the maintainer, see [Decision-0018](Decision-0018-Model-free-background-from-the-whole-well).

## Consequences
- Stale stacks can no longer enter a chain, unless the first step leaves one in place for a position it did not rewrite. That case was not tested.
- The library functions take `source_stacks` as an optional argument, and keep the prefix without it.

See [Preprocessing](Feature-Preprocessing).
