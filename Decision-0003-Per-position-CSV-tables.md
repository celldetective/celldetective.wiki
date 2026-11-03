| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2023-07-26 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/processes/track_cells.py`, `celldetective/utils/data_loaders.py` |

The date is the earliest commit found where the tracking script writes a CSV (`7fa31e61`).

## Context
Single-cell results have to be stored somewhere that both the software and the people working on the experiment can use.

## Decision
Each position keeps its own table per population, as `output/tables/trajectories_<population>.csv`.

## Rationale
From the maintainer:
- CSV was convenient because collaborators who do not program can read it.
- A position was a good unit of storage, because when looking at user interactions, most users work on one position at a time.

## Alternatives
None recorded.

## Consequences
- Tables open in a spreadsheet, with no software needed.
- Work on one position reads and writes only that position's table.
- Analyses across positions have to load and combine the tables each time (`data_loaders.py`).
- CSV cannot hold nested data, which led to [pickled neighbor lists](Decision-0004-Pickled-neighbor-lists).

See [Experiment projects](Feature-Experiment-projects), [Tracking](Feature-Tracking) and [Table explorer](Feature-Table-explorer).
