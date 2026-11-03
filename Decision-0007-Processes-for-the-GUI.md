| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2024-10-15 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/processes/unified_process.py`, `celldetective/scripts/track_cells.py`, `celldetective/gui/interactions_block.py` |

The date is the first process found (`903c51f3`, "first working progress bar on segmentation task with multiprocessing"). Tracking and measurement followed the next day (`4665bafb`).

## Context
At first, every stage ran through a script in `celldetective/scripts`. Process classes were added later for the GUI.

## Decision
Processes are the route the GUI uses, and should now cover most of what the scripts did there. What stays open is the route for scripting: the maintainer is considering keeping the `*_at_position` functions for people who use celldetective from Python only.

## Rationale
From the maintainer: the two routes are historical. Before processes, there was only the script route, and the processes should now cover most of the script routes, which became deprecated. The functions may still be wanted for API use, when scripting only.

From the commit subjects: processes brought progress bars and the ability to interrupt a task.

## Alternatives
None recorded.

## Consequences
At `59bc7c5`, these still use the script route, and none has a deprecation warning:

| Still on the script route | Evidence |
|---|---|
| Public library functions `segment_at_position`, `segment_from_threshold_at_position`, `track_at_position`, `measure_at_position`, `analyze_signals_at_position`, `rel_measure_at_position`, `train_segmentation_model`, `train_signal_model` | Each launches a script with `subprocess.run` |
| One GUI path: measuring pairs without computing a neighborhood | `process_neighborhood` calls `rel_measure_at_position` |
| Both demo notebooks | `ADCC_analysis_demo.ipynb`, `synthetic_parameter_recovery.ipynb` |
| Tests | `test_notebooks.py`, `test_interactions.py` |

Keeping these functions does not settle whether they keep launching scripts. While scripts and processes both exist, a fix can be needed in both ([BAT-2](Feature-Batch-processing)).

See [Batch processing](Feature-Batch-processing) and [Decision 0001](Decision-0001-One-neighborhood-implementation).
