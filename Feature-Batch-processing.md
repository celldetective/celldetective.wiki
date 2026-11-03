| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Divergent |
| Availability | Released: `unified_process.py`, `workers.py` and `log_manager.py` are unchanged since `v1.6.5`. `process_block.py` differs on `dev` and on this branch. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/processes/unified_process.py`, `celldetective/gui/process_block.py`, `celldetective/gui/workers.py`, `celldetective/log_manager.py` |

## Summary
The process panel runs segmentation, tracking, measurement and event detection for the selected wells and positions in one spawned process, with one progress window. Logs of the child process and its libraries are forwarded to the parent and to a per-session file in the user's home folder. The same stages can also be reached from Python, through separate routes described under Consistency.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | `UnifiedBatchProcess._run_batch` builds the workers once, then loops over wells and positions. `PositionSkipped` raised while building a worker aborts with a status message. Missing: a failure to load the event model only logs and turns the step off, so the batch completes without it. |
| Library API | Partial | `segment_at_position`, `track_at_position`, `measure_at_position` and `analyze_signals_at_position` exist, but launch `scripts/*.py` through `subprocess.run`, one position at a time, without the batch runner. |
| GUI | Done | `ProcessPanel` with `collect_batch_structure`. `ProgressWindow` shows errors in a message box (`workers.py`, `__on_error`). |
| Validation | N/A | Orchestration only. |
| Tests | Partial | CI run 37377429896 at `a8c6139` (`v1.6.5`): `Test package` and `Test GUI` succeeded. Not run locally. `tests/gui/test_thread_lifetime.py` covers thread cleanup. Missing: no test names `UnifiedBatchProcess`, `TrackingProcess` or `SignalAnalysisProcess`. GUI tests reaching them through buttons were not traced. |
| User docs | Not assessed | Not checked as a topic of its own. |
| Changelog | Not assessed | Entries in `1.5.x` and `1.6.x` mention progress windows; not traced against the code. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| One implementation for library and GUI | [Neighborhood unification](Feature-Neighborhood-unification) | Divergent | Each stage has up to three routes: library functions, `scripts/` and `processes/`. `detect_events.py` says "Logic adapted from analyze_signals". The scripts are historical and the GUI has moved to processes ([Decision 0007](Decision-0007-Processes-for-the-GUI)), but public functions still use them, and they may stay for scripting. [Decision 0001](Decision-0001-One-neighborhood-implementation) removes the duplication for neighborhoods only. |
| Segmentation input | Library `segment_frame` | Minor drift | `segment_frame` applies `_fix_no_contrast`; `SegmentCellDLProcess` does not, although `load_frames` leaves that to its callers. See [Segmentation](Feature-Segmentation). |
| Logging | Whole package | Consistent | `get_logger` is used across modules; `grep` finds only 3 lines starting with a bare `print`. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| BAT-1 | A batch can end normally with event detection skipped when the model fails to load. | The window finishes and tables lack the event columns. Only the log says why. | Check the log, then detect events again. | `unified_process.py`, `_run_batch` | None |
| BAT-2 | A fix made in one route does not reach the others. | Python and GUI users can get different behaviour from the same step. | None for users. | Consistency table above | None |

## Remaining work
1. Move the remaining GUI path off the scripts, and decide how the `*_at_position` functions run if they stay for scripting ([Decision 0007](Decision-0007-Processes-for-the-GUI)): keep the scripts, or call code shared with the processes, so that a fix reaches both.
2. Show a failed model load in the progress window rather than only in the log.
3. Add a test that runs `UnifiedBatchProcess` over two positions.

## Related
[Experiment projects](Feature-Experiment-projects), [Segmentation](Feature-Segmentation), [Tracking](Feature-Tracking), [Measurements](Feature-Measurements), [Event detection](Feature-Event-detection)
