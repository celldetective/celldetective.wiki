| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2023-07-17 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/gui/configure_new_exp.py`, `celldetective/utils/experiment.py` |

The date is the earliest commit found with `create_subfolders` (`934a0863`). The format may be older.

## Context
Celldetective needs one layout that every analysis step can read, for experiments that compare several conditions.

## Decision
An experiment is a folder of wells, each holding position folders, with the conditions of each well written in `config.ini`.

## Rationale
From the maintainer: the software was developed to address multi-condition experiments, which are usually conducted with multiwell plates. The folders follow the plate, so a well is a condition and a position is a field of view within it.

## Alternatives
None recorded.

## Consequences
- Conditions map directly to wells, which is what per-well comparison and pooling rely on.
- An experiment that is not plate-like still has to be expressed as wells and positions.
- Discovery depends on folder names ([EXP-2](Feature-Experiment-projects)), and every well starts with the same number of positions ([EXP-1](Feature-Experiment-projects)).

See [Experiment projects](Feature-Experiment-projects) and [Per-position CSV tables](Decision-0003-Per-position-CSV-tables).
