| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released: `configure_new_exp.py`, `control_panel.py` and `InitWindow.py` are unchanged since `v1.6.5`. `utils/experiment.py` differs on both `dev` and this branch. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/utils/experiment.py`, `celldetective/gui/configure_new_exp.py`, `celldetective/gui/InitWindow.py`, `celldetective/gui/control_panel.py` |

## Summary
An experiment is a folder that mimics a plate: wells `W1`, `W2`, and so on, each holding position folders with a `movie` subfolder, plus a `config.ini` at the root for calibration, channels, populations and per-well conditions. Every later step reads this layout. The start window creates or opens a project, and the control panel selects the wells and positions the other panels act on. [Data organization](https://celldetective.readthedocs.io/en/latest/concepts/data-organization.html) is the user-facing description.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Done | `ConfigNewExperiment.create_config` refuses a missing target folder, no channel, repeated or gapped channel indices, no population and an existing name, then `create_subfolders` and `create_config_file` write the tree and `config.ini`. Read, not run. |
| Library API | Done | `utils/experiment.py`: `get_config`, `get_positions_in_well`, `get_experiment_populations`, `collect_experiment_metadata`, `locate_stack`, `locate_labels`, `get_position_table`. |
| GUI | Done | `AppInitWindow` and `ControlPanel` wire new, open, recent, demo download and the well and position lists. `tests/gui/test_new_project.py`, `test_project.py` and `test_control_panel.py` drive them. |
| Validation | N/A | No scientific estimate. Calibration values are taken as typed. |
| Tests | Partial | CI run 37377429896 at `a8c6139` (`v1.6.5`): `Test package` and `Test GUI` succeeded on Linux and Windows, Python 3.9 to 3.11. Not run locally. `tests/test_movie_prefix.py` covers prefix discovery. Missing: `test_new_project.py` keeps most of its older tests commented out. |
| User docs | Partial | `concepts/data-organization.rst` and `reference/settings.rst` match the sections written by `create_config_file`, spot-checked. Missing: `segment.rst` and the README still say "up to two" populations. |
| Changelog | Not assessed | Entries on this area were not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Stated population limit | Documentation | Minor drift | `add_custom_population` has no upper limit; the README and `segment.rst` say up to two. See [More than two populations](Concept-More-than-two-populations). |
| User settings location | Session logs | Minor drift | Logs go to a folder in the user's home (`celldetective/__init__.py`), but `recent.txt` and `threads.json` live in the installed package folder (`InitWindow.py`). |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| EXP-1 | Every well gets the same number of positions when a project is created. | A plate with uneven sampling starts with empty folders. | Delete or add folders on disk, following the naming rule. | `create_subfolders` | None |
| EXP-2 | Well and position discovery depends on names: a position of `W3` must start with `3`. | A folder renamed by hand disappears from the software, without an error. | Keep the generated names. | `get_positions_in_well` | None |
| EXP-3 | No Z-stack support: an experiment has no Z axis. Slices without time are read as frames, and a movie with slices and time as one maximum intensity projection per time point. | Segmentation and measurements never see the slices of a time-lapse. | Split the slices into positions, or project another way, before import. | `_to_tzc`, `_reshape_series_to_tyxc`, [Decision-0039](Decision-0039-Z-with-time-is-projected); `reference/file-formats.rst` since `b7f7262b` | None |
| EXP-4 | Suspected: a read-only install folder breaks the recent list. | Opening a project could fail on a shared or managed installation. | Install in a user-writable environment. | `open_directory` writes `recent.txt`, and no guard was seen around it. Not run. | None |

## Remaining work
1. Correct the population statement once [More than two populations](Concept-More-than-two-populations) settles.
2. Move `recent.txt` and `threads.json` to the user folder that already holds the logs, or confirm they stay.
3. Restore or delete the commented tests in `tests/gui/test_new_project.py`.

## Related
[Decision 0002](Decision-0002-Plate-style-experiment-folders), [Decision 0003](Decision-0003-Per-position-CSV-tables), [Image loading](Feature-Image-loading), [Table schema](Feature-Table-schema), [Batch processing](Feature-Batch-processing), [Preprocessing](Feature-Preprocessing), [More than two populations](Concept-More-than-two-populations)
