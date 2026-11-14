| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Consistent |
| Availability | On `dev` (PR #41, `1d98402`), not on `main`. The branch `feat/contact-hazard-synthetic` holds an older pre-review copy that conflicts with it. |
| Verified at | `e5ce790` on `dev`, 2026-11-02 |
| Code | `celldetective/gui/annotator_common.py`, `celldetective/utils/event_status.py` |

## Summary
The event, interaction and phenotype annotators share one layer for movie controls, options, new class dialog, export and save log, and the stack viewers share frame reading, labels and profile. The refactor comes with a list of annotator bugs fixed. No behaviour is meant to be new apart from those fixes.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Done | `tests/gui/test_annotators_workflow.py` names the claimed fixes (`test_submit_without_option_keeps_the_cell`, `test_options_are_cleared_between_cells`, `test_lines_do_not_pile_up`, `test_next_pair_in_one_click`), with CI green at `e5ce790`. Read through the diff stat, PR body and test names, not line by line. |
| Library API | N/A | These are windows. The status logic in `event_status.py` is imported by `signals.py` and `detect_events.py`. |
| GUI | Done | `Test GUI` succeeded on the Full jobs at `e5ce790` (all 16 jobs success). |
| Validation | N/A | No scientific estimate is produced. Status values have `tests/test_event_status.py`. |
| Tests | Done | Workflow tests per annotator. CI run 39024595709 at `e5ce790`: all 16 jobs success. Not run locally. |
| User docs | Not assessed | No docs change on `dev` in this refactor. Whether any page describes the old behaviour was not checked. |
| Changelog | Done | `dev` `CHANGELOG.md`, from `c8dae68`. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Implementation | The three annotators | Consistent | Shared mixins in `annotator_common.py`, per the PR body. |
| Data | Signal detection | Consistent | The class to status rule is in one place: `signals.py` and `detect_events.py` import `write_event_status`. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| ANN-1 | Tables classified earlier keep the old status of class 2 cells until events are detected or annotated again. | An experiment can mix old and new status values for class 2 cells across positions. | Detect or annotate events again. | `dev` `CHANGELOG.md` | None |

## Resolved limitations
ANN-2 was withdrawn on 2026-11-14: it misread a CHANGELOG line. The phenotype annotator needs the population table (`trajectories_<population>.csv`), which measurement writes without tracking, and handles tables with `ID` only (`MeasureAnnotator.locate_tracks` through `BaseAnnotator._table_missing`, `update_frame_logic`; `control_panel.py` enables its button on the same file). Checked by reading; since `7597c741` and `b89860d7` (local `dev`), the message for a missing table names it and says what writes it.

| ID | Guarded by | Resolved by |
|---|---|---|
| ANN-2 | Nothing | Withdrawn, not a limitation |

## Remaining work
1. Keep the `dev` version when merging into the feature branch, since the branch copy lacks "simplify annotators and viewers after review".
2. Run a docs check through `documentation-writer`.

## Related
[Release 1.7.0](Release-1-7-0), [Neighborhood unification](Feature-Neighborhood-unification)
