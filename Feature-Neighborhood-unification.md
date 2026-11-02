| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Branch `feat/contact-hazard-synthetic` only (`f2ab728`, `59bc7c5`). Conflicts with `dev`, which patched the old copies. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| Code | `celldetective/neighborhood.py`, `celldetective/processes/compute_neighborhood.py` |

## Summary
One neighborhood implementation for the library and the GUI, where there were two copies of the loops, and one progress window across a whole batch of wells and positions. Biologists see the progress window and a set of fixes; the risk is that every neighborhood result in the software now comes from rewritten code.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | `compute_neighborhood.py` imports and calls `compute_neighborhood_at_position`. `f2ab728` states "the same outputs on 208 simulator cases"; that comparison with the old code was not reproduced. Missing: reconciliation with the `dev` fixes in the same code. |
| Library API | Done | Names imported by the `dev` neighborhood tests exist at `59bc7c5` (checked with `grep`). |
| GUI | Partial | `NeighborhoodProcess._run_batch` and `collect_batch_structure` are present. Missing: `Test GUI` was skipped in CI at `59bc7c5`. |
| Validation | Done | `tests/test_neighborhood_configurations.py` checks configurations against the simulator oracle, with no failure in CI at `59bc7c5` on Full 3.11 (Linux and Windows). |
| Tests | Partial | Those tests exist and ran on Full 3.11 only. Missing: the tests added to `tests/test_neighborhood.py` on `dev` have not run against this implementation, and the GUI tests have not run at this commit. Not run locally. |
| User docs | N/A | Internal change: options and outputs stay the same except for the fixes in the CHANGELOG. |
| Changelog | Done | `[Unreleased]` "Fixed" lists the batch window and the neighborhood fixes. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Library and GUI share one implementation | Its former GUI copy | Consistent | `f2ab728`: the GUI process calls the library rather than keeping its own loops. |
| Batch and progress | Process panel | Consistent | `collect_batch_structure` on `ControlPanelBlock`, per `59bc7c5`. |
| Column naming | The `dev` fix | Minor drift | `dev` fixes the 2 px name by replacing only the first `_2_`; this branch uses `_population_column`, replacing `neighborhood_2_`. Both aim at the same names; equivalence not verified. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| NBH-1 | Tables computed earlier with a 2 px distance keep their wrong column names. | Pair tables, plots and annotators cannot find those neighborhoods. | Compute the neighborhood again. | `dev` `CHANGELOG.md` | None |

## Remaining work
1. Merge `dev`, keeping this implementation and checking the 2 px names with the `dev` tests.
2. Run the `dev` neighborhood tests and `Test GUI` against the merge.
3. Decide on the removed public-named helper `celldetective.neighborhood.sign` (no importer in the repo), and note it in the CHANGELOG if it stays removed.

## Related
[Decision 0001](Decision-0001-One-neighborhood-implementation), [Release 1.7.0](Release-1-7-0), [Annotators and viewers](Feature-Annotators-and-viewers)
