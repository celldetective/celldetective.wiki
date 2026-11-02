| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Uncommitted working tree only: on no branch and not pushed. |
| Verified at | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| Code | `celldetective/events.py`, `celldetective/gui/survival_ui.py` |

## Summary
Extends the survival window with survival against time in contact rather than time, a cure model for the fraction of cells that never have the event, and pair populations split by encounter with causes of ending. At `HEAD`, `celldetective/events.py` has only `switch_to_events` and `compute_survival`, so all of this exists in the working tree alone.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Functions for each claim exist (`compute_survival` with `exposure`, `fit_cure_model`, `split_pairs_by_encounter`, `encounter_endings`, `fit_contact_survival`). Their branches were not audited. Missing: nothing is committed. |
| Library API | Done | `celldetective/events.py`: usable without Qt, every public function has a docstring (checked with `ast`). |
| GUI | Partial | `survival_ui.py` has the exposure choice, the encounter populations and `contact_ending_plot`. Missing: never exercised in CI. |
| Validation | Partial | `test_cure_model_recovers_the_resistant_fraction` checks recovery on simulated data, and the notebook part II uses the model. Missing: no real data, and part II does not run in CI. |
| Tests | Partial | Tests exist: 5 new in `tests/test_events.py`, 3 new in `tests/gui/test_survival_ui.py`. Passed on a copy of the working tree (Python 3.12 for the library, Python 3.11 with PyQt5 offscreen for the GUI), never in CI. |
| User docs | Done | `docs/source/how-to-guides/basics/plot-survival.rst` covers exposure and encounters (uncommitted). Spot-checked against the `split_pairs_by_encounter` docstring: the `t_encounter` and censoring rules match. |
| Changelog | Done | `[Unreleased]` entries "Survival against contact exposure" and "Encounters", in the uncommitted part of the file. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Naming | Hazard model | Minor drift | `FrameToMin` here, `frame_to_min` in `hazard.py`. |
| Library and GUI share one implementation | Hazard model | Consistent | `contact_ending_plot` calls `fit_contact_survival` and `split_shared_events`. |
| Data | Hazard model | Consistent | The guide points exposure to `contact_exposure` of `celldetective.hazard`. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| CSV-1 | A contact already under way when the pair is first seen has an unknown start, and that encounter is left out. | Long contacts present at the start of the movie are under-represented, so contact durations can read short. | Start imaging before contacts form. | `split_pairs_by_encounter`; `plot-survival.rst` | None |
| CSV-2 | An event counts for an encounter only during it or within the chosen event window after it. | With a window shorter than the delay between hit and visible death, lethal encounters are counted as censored. | Estimate the delay first (hazard lag scan), then set the window. | `plot-survival.rst`, "event window" | None |
| CSV-3 | The cure model assumes a constant event rate among sensitive cells. | Against time, a plateau can also come from cells seldom exposed, so it does not prove resistance. | Fit against exposure rather than time. | `fit_cure_model` docstring | None |

## Remaining work
1. Commit and push this work.
2. Get its tests through CI, including `Test GUI`.
3. Run the notebook part II with `CELLDETECTIVE_FULL_NOTEBOOKS=1`.
4. Try the window on one real experiment.

## Related
[Release 1.7.0](Release-1-7-0), [Hazard model](Feature-Hazard-model)
