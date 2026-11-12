| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released, with 132 changed lines in `tableUI.py` on this branch for contact episodes. `utils/stats.py` and `table_ops/_maths.py` are unchanged since `v1.6.5`. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/gui/tableUI.py`, `celldetective/gui/table_ops/_maths.py`, `celldetective/utils/stats.py` |

## Summary
A spreadsheet window over single-cell tables: compute new columns, query, collapse tracks or pairs, plot distributions, and compute a KS test and Cliff's delta between groups. Saving can write back to each position's table. The [Table Explorer guide](https://celldetective.readthedocs.io/en/latest/table_exploration.html) covers usage.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | `compute_pvalue`, `compute_effect_size` and `save_as_csv_inplace_per_pos` read in full. Missing: the other actions and plot branches were only outlined, not followed. |
| Library API | Partial | `test_2samp_generic` is importable. Missing: track collapsing and plotting live in the window, and were not found as library functions. |
| GUI | Done | `test_tableui.py` (25), `test_table_ops.py` (17), `test_tableui_advanced_plots.py`, `test_pivot_export.py`, `test_pivot_resize.py`. |
| Validation | Partial | Colouring thresholds are tested. Missing on this branch: results of `test_2samp_generic` compared with known values. PR [#48](https://github.com/celldetective/celldetective/pull/48), not merged, adds `tests/test_stats.py`, checking it against `scipy.stats.ks_2samp` and the `cliffs_delta` package. The PR drops that package from `requirements.txt`, so the Cliff's delta check runs only where it is installed (`importorskip`); the fixed-value Cliff's delta tests run everywhere. |
| Tests | Done | Those files. CI run 37377429896 at `a8c6139` succeeded. Not run locally. |
| User docs | Partial | `table_exploration.rst` covers the plots. Whether it explains the one-sided KS test and what a row represents was not checked. |
| Changelog | Not assessed | Not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Statistics | [Hazard model](Feature-Hazard-model) | Minor drift | The hazard work treats wells as a question of replicates ([HAZ-1](Feature-Hazard-model)). The table's tests treat each row as independent. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| TAB-1 | The KS test and Cliff's delta treat every row of the table as an independent sample. | In a per-frame table one cell counts once per frame, and cells of one well count as replicates. With thousands of rows, tiny differences give very small p-values that do not show a reproducible effect. | Collapse tracks first, and compare well or experiment means. | `test_2samp_generic`; `compute_pvalue` passes `self.data` | None |
| TAB-2 | The KS test is one-sided, so the table has a direction, and no multiple-testing correction is applied. | Reading one cell alone can suggest no difference when the effect goes the other way, and many comparisons yield false positives. | Read both cells of a pair, and correct when comparing many groups. | `ks_2samp` with `alternative="less"` in `utils/stats.py` | None |
| TAB-3 | Saving in place overwrites `trajectories_<population>.csv` for each position, leaving only a log entry. | Deleted columns cannot be recovered without recomputing them. | Keep a copy first. | `save_as_csv_inplace_per_pos` | None |

## Remaining work
1. State in the window what a row is, and warn when a test runs on per-frame rows.
2. Offer a comparison at the well level.
3. Add known-value tests for `test_2samp_generic`: written in PR [#48](https://github.com/celldetective/celldetective/pull/48) with the shared tests of [Decision 0043](Decision-0043-Curves-are-tested-on-pooled-cells), not merged.

## Related
[Table schema](Feature-Table-schema), [Test suite and CI](Feature-Test-suite-and-CI), [Measurements](Feature-Measurements), [Population plots](Feature-Population-plots), [Hazard model](Feature-Hazard-model)
