| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2024-01-02 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/neighborhood.py`, `celldetective/utils/data_loaders.py` |

The date is the earliest commit found with `to_pickle` in `neighborhood.py` (`130ec929`).

## Context
Tables are stored as [CSV per position](Decision-0003-Per-position-CSV-tables). A neighborhood needs, for each cell at each frame, a list of neighbors, each described by a dictionary (`id` and other values, `_fill_neighborhood_at_t`).

## Decision
Keep the neighbor lists in a pickle beside the CSV, `trajectories_<population>.pkl`, and keep the counts in the CSV.

## Rationale
From the maintainer: the neighborhood needed an expanded structure, with dictionaries inside the table, so a broader format than CSV was needed.

## Alternatives
None recorded.

## Consequences
- Counts stay readable in a spreadsheet, while lists keep their structure for Python.
- One table now exists as two files. `_save_position_tables` writes both, `_merge_pickled_neighborhoods` brings the lists back, and tracking again deletes the pickle.
- The two can diverge: the Table explorer saves only the CSV, and the pair annotator prefers the pickle ([NEI-6](Feature-Neighborhoods-and-pairs)).
- People who do not program cannot read the neighbor lists.

Inference, not stated by the maintainer: a pickle can fail to load under a different pandas version, and loading one from an untrusted source can run code. That matters when experiments are shared. Neither was tested here.

See [Neighborhoods and pairs](Feature-Neighborhoods-and-pairs).
