| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-03 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/gui/preprocessing_block.py`, `celldetective/preprocessing.py` |

## Context
With an empty movie prefix, the default of a new project, or with the prefix set to `Corrected_` as the guides ask, a new run reads the previous output. Each run then corrected the corrected stack and added a `Corrected_` to its name.

## Decision
Before a run, the GUI lists the selected stacks that a correction wrote, with the stack each one would produce ("Reads:", "Writes:"). The user chooses "Correct again" or Cancel, and Cancel is the default.

## Rationale
From the maintainer: a popup warns the user, who can accept or refuse, and it shows the name the new stack will take. Correcting a corrected stack can be intended, so it is not forbidden.

## Alternatives
None recorded.

## Consequences
- The guard is in the GUI only: `correct_background_model` and the other library functions still correct a corrected stack without warning ([PRE-19](Feature-Preprocessing)).
- A stack is recognised by its `Corrected_` name, so a renamed one is not caught.

See [Preprocessing](Feature-Preprocessing).
