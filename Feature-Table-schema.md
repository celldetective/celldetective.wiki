| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Divergent |
| Availability | Released. On this branch `data_cleaning.py` gains contact episode code (`e935e059`), and `v1.6.5` lacks the `numeric_only` fix of `dev`. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/utils/data_cleaning.py`, `celldetective/utils/data_loaders.py`, `celldetective/utils/parsing.py`, `celldetective/processes/load_table.py` |

## Summary
Every analysis reads the columns of `output/tables/trajectories_<population>.csv`, one row per cell and frame ([Decision 0003](Decision-0003-Per-position-CSV-tables)). The column names are a contract between steps, and with anyone's own scripts, but no file defines it. This page records the convention found in the code.

| Written by | Columns |
|---|---|
| Identity | `TRACK_ID` if tracked, otherwise `ID` (`extract_identity_col`), and `FRAME` |
| Tracking | `POSITION_X`, `POSITION_Y`, `POSITION_X_um`, `POSITION_Y_um`, `t`, `class_firstdetection`, `t_firstdetection`, and with bTrack `state`, `generation`, `root`, `parent`, `dummy` (seen in `examples/demo`) |
| Measurements | Channel-based names for intensities (`rename_intensity_column`), plus shape names from `regionprops` ([reference](https://celldetective.readthedocs.io/en/latest/reference/measurements.html)) |
| Events | `class_<event>`, `t_<event>`, `status_<event>`; without a label `class`, `t0`, `status` (`signals.py`) |
| Neighborhoods | `<metric>_count_neighborhood_(<A>-<B>)_<method>_<radius>_px`, with `_s0` and `_s1` variants, as documented in the reference |
| Pairs table | `REFERENCE_ID`, `NEIGHBOR_ID`, `reference_population`, `neighbor_population` |
| Added on loading only | `position`, `well`, `well_index`, `well_name`, `pos_name`, the `Labels` and `Metadata` of `config.ini` (`load_experiment_tables`) |

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Steps write and read these names, and `load_experiment_tables` adds the conditions. Missing: no definition or check of the schema in one place, see SCH-1. |
| Library API | Partial | `get_position_table`, `load_experiment_tables`, `extract_identity_col`, `population_from_table_name`. Missing: `get_position_table` is defined in both `data_loaders.py` and `experiment.py`. |
| GUI | Done | `TableLoaderProcess` loads tables with progress for the [Table explorer](Feature-Table-explorer). Queries handle special characters through `extract_cols_from_query`. |
| Validation | N/A | Naming only; values are validated on each feature's page. |
| Tests | Partial | `test_tracking.py`, `test_measure.py`, `test_signals.py` and `test_data_cleaning_collapse.py` read columns. Not run locally. At `59bc7c5`, collapse tests fail in CI, see [TST-2](Feature-Test-suite-and-CI). Missing: no test pins the full set of columns a step must produce, as far as a search by file name shows. |
| User docs | Partial | `reference/measurements.rst` covers measurement and neighborhood names. Missing: it names the table `trajectories.csv` or `tracked_data.csv`, whereas the code writes `trajectories_<population>.csv`; `reference/file-formats.rst` does not mention columns; track, event and loading columns have no reference page that `grep` could find. |
| Changelog | N/A | A convention rather than a change. Changes to names appear under each feature. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Configurable names | `column_labels` | Minor drift | `column_labels` appears on about 300 lines, while `"TRACK_ID"` is written as a literal on about 180. Other names would not work everywhere. |
| Event columns | Named events | Minor drift | `t0` without a label against `t_<event>` with one, while class and status keep their prefix. |
| Meaning of `well_index` | Table and position information | Divergent | In the table it is the number in the well name (`W3` gives 3). In `df_pos_info` from the same function, it is a running count of wells with tables. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| SCH-1 | No schema version or registry. | A renamed column does not raise an error by itself: tables from older versions can lack options or columns, and only the code at each read site decides what happens. | Re-run the step on old tables. | `grep` over `celldetective/` | None |
| SCH-2 | Conditions and well names are not in the CSV on disk: they are added when loading. | A position's CSV opened in Excel or R has no condition. Comparing conditions requires loading through the software. | Export from the [Table explorer](Feature-Table-explorer) or use `load_experiment_tables`. | `load_experiment_tables` | None |
| SCH-3 | `well_index` means two things. | A script joining the table with `df_pos_info` on it gets wrong matches when numbering has gaps or wells have no table. | Join on `well_name`. | `load_experiment_tables` | None |
| SCH-4 | Measurement columns that are entirely empty are dropped, as are `Unnamed` columns. | A measurement giving no value for any cell in a position disappears from that position's table, so positions in an experiment can have different columns. | Expect missing columns when combining positions in your own scripts. | `_remove_invalid_cols`, called from `measure.py` and `measure_cells.py` | None |

## Remaining work
1. Write the reference for track, event and loading columns and correct the table name in `measurements.rst`, through `documentation-writer`.
2. Define the required columns of each step in one module, and test them.
3. Rename one of the `well_index` columns, with a note in the CHANGELOG since scripts may depend on it.
4. Remove the second `get_position_table`.

## Related
[Decision 0003](Decision-0003-Per-position-CSV-tables), [Decision 0004](Decision-0004-Pickled-neighbor-lists), [Tracking](Feature-Tracking), [Measurements](Feature-Measurements), [Event detection](Feature-Event-detection), [Neighborhoods and pairs](Feature-Neighborhoods-and-pairs), [Table explorer](Feature-Table-explorer)
