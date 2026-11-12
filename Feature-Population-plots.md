| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released: `plot_signals_ui.py` and `plot_measurements.py` are unchanged since `v1.6.5`. `survival_ui.py`, `generic_signal_plot.py` and `events.py` have uncommitted changes, covered by [Contact survival](Feature-Contact-survival). |
| Verified at | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/gui/survival_ui.py`, `celldetective/gui/plot_signals_ui.py`, `celldetective/gui/generic_signal_plot.py`, `celldetective/gui/plot_measurements.py`, `celldetective/events.py` |

## Summary
Population-level views in the Analyze tab: Kaplan-Meier survival between two events, and mean signals synchronised on an event, per position and pooled per well. [Contact survival](Feature-Contact-survival) extends the survival window, and the [Hazard model](Feature-Hazard-model) is a separate window. Guides cover [survival](https://celldetective.readthedocs.io/en/latest/how-to-guides/basics/plot-survival.html) and [synchronised signals](https://celldetective.readthedocs.io/en/latest/how-to-guides/basics/plot-synchronized-time-series.html).

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | `compute_survival` fits `KaplanMeierFitter`, and `generate_synchronized_matrix` builds mean signals. Read in part, not run. Missing: `ConfigMeasurementsPlot` (`plot_measurements.py`, about 1600 lines) has no caller in the package on this branch, `main` or `dev`, only in `tests/gui/test_plot_widgets.py`. Its button was commented out and then removed in `b76ec479`. Confirmed unreachable on 2026-11-12; its removal is in PR [#47](https://github.com/celldetective/celldetective/pull/47) (`chore/remove-plot-measurements`, to `dev`), not merged. |
| Library API | Partial | `compute_survival` and `mean_signal` are importable. Missing: the synchronisation used by the window is a method of the window. |
| GUI | Done | `AnalysisPanel` opens both windows. `test_survival_ui.py` (20), `test_plot_widgets.py` (7). |
| Validation | Partial | `tests/test_events.py` checks survival: 10 tests in the working tree, 1 committed. Missing: no check of mean signals against a known response was found, and `mean_signal` is not named in any test. |
| Tests | Partial | Those files. CI run 37377429896 at `a8c6139` succeeded for the committed versions. Not run locally. Missing: the uncommitted versions have never been through CI. |
| User docs | Done | `analysis.rst`, `concepts/survival.rst` and two how-to pages. Spot-checked, not audited. |
| Changelog | Not assessed | Not traced for the base windows. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Shared code | `plot_signals_ui.py` and `plot_measurements.py` | Minor drift | Both define `generate_synchronized_matrix`. |
| Statistics | [Hazard model](Feature-Hazard-model) | Minor drift | Survival gives intervals, but no `logrank` was found in the survival windows. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| PLT-1 | Survival curves can be compared only by eye, as no test between curves is offered. | Overlap of the bands is easily over-read as a test of difference. | Use the [Hazard model](Feature-Hazard-model), or export and test elsewhere. | No `logrank` in `survival_ui.py` or `generic_signal_plot.py` | Addressed in PR [#48](https://github.com/celldetective/celldetective/pull/48), not merged: [Decision 0043](Decision-0043-Curves-are-tested-on-pooled-cells) |
| PLT-2 | Pooled curves treat every cell as independent, so the band reflects the number of cells rather than variation between wells. | Narrow bands from many cells of one well look more certain than the experiment is. | Compare between wells and experiments. | `compute_survival` | None |
| PLT-3 | Kaplan-Meier assumes censoring does not depend on the outcome, and cells leaving the field or lost by tracking are censored. | If dying cells are lost more often, survival is overestimated. | Check tracking around events. | Inference from the estimator | None |
| PLT-4 | With a reference time common to all cells, durations are relative to imaging rather than to the biological start. | Curves shift with the delay before imaging. | Keep that delay constant, or choose a per-cell reference. | `concepts/survival.rst` | None |
| PLT-5 | Suspected: a mean signal aligned on an event is averaged over fewer cells away from the event. | The ends of a trace can show noise or a change in who is present, rather than a response. | Check the number of cells per time point. | Inferred from `generate_synchronized_matrix`; not measured | None |

## Remaining work
1. Commit the working tree changes, then re-verify this page.
2. Merge the removal of `plot_measurements.py` (PR [#47](https://github.com/celldetective/celldetective/pull/47)).
3. Check mean signals on the simulator.
4. Merge the tests between curves (PR [#48](https://github.com/celldetective/celldetective/pull/48), [Decision 0043](Decision-0043-Curves-are-tested-on-pooled-cells)), then re-assess PLT-1.
5. Decide whether to drop `cliffs_delta` from `requirements.txt`: PR #48 no longer imports the package.

## Related
[Contact survival](Feature-Contact-survival), [Hazard model](Feature-Hazard-model), [Event detection](Feature-Event-detection), [Table explorer](Feature-Table-explorer)
