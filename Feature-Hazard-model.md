| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Divergent |
| Availability | Branch `feat/contact-hazard-synthetic` only: not on `main` or `dev`, in no tag. Lag scan, delay range and event rates are uncommitted |
| Verified at | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| Code | `celldetective/hazard.py`, `celldetective/gui/hazard_ui.py` |

## Summary
A Cox model with time-varying covariates, in the Analysis tab under Survival. It relates an event of the cells (their death, say) to their contacts, their measurements and the conditions of their wells, frame by frame. The window also gives a lag scan, a delay range, event rates by level and the event after each contact episode. User guide: `docs/source/how-to-guides/advanced/relate-contacts-to-an-event.rst`.

**How finished it is.** The computation is sound and mostly well tested: it recovers known effects on synthetic data and stays calibrated on a null experiment. It is not ready to release as it stands, for three reasons:

1. Most of the newer work exists only as uncommitted changes.
2. CI is red at this commit, and the GUI tests did not complete there.
3. Comparing conditions between wells can report confident effects that are not there, or report no effect where there is one, without any warning.

Use it for exploring contacts within a well. Do not yet use its intervals to conclude on differences between conditions.

**Consistency.** It matches its siblings in code structure, column names and result windows. It departs from them on replicates, on the time axis and on progress reporting.

## What this page read
The working tree, not only the commit. That tree was still being edited on 2026-11-02, while this page was written, so re-verify it once the work is committed.

- **Checks A to N and first test run:** a copy with `hazard.py` at SHA-1 `5f3dd3f2afd1`.
- **Checks B, C and D repeated:** a later copy with `hazard.py` at `c880356e6ebc`. The results were identical.
- **Edits up to `hazard.py` `94a889edea70` and `hazard_ui.py` `d0b032b2dd5c`:** read as a diff, and the tests were run on them. They move code into helpers and handle empty tables and fits; no statistical change was seen. Nothing guards HAZ-4 or HAZ-8 yet.

| Part | At `59bc7c5` (pushed) | Working tree only |
|---|---|---|
| Long table, Cox fit, sweep over neighborhoods and conditions, condition covariates, episodes | Yes | |
| `fit_hazard_per_lag`, `peak_lag`, `fit_delay_range`, `delay_range`, `event_rates`, `contact_exposure` | | Yes |
| Survival against contact exposure and encounters (the sibling use of the same data) | | Yes |
| Their docs, changelog entries and tests (library test functions 21 to 26, GUI 7 to 11) | | Yes |

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Every advertised option has a path that runs. `hazard.py` `time_varying_table`, `fit_hazard`, `fit_hazard_per_lag`, `fit_delay_range`, `event_rates`, `episode_outcomes` hold no stubs or TODO. Missing: `ConfigHazard.run` does not refuse a condition covariate with a baseline per well, which gives "no clear effect" whatever the data (HAZ-4, check B). A neighborhood missing from some positions counts as no contact (HAZ-8, check C) |
| Library API | Done | All logic is in `celldetective/hazard.py`, importable without Qt, with docstrings on public functions. Plots stay in `gui/hazard_ui.py`, so the demo notebook imports `delay_range_plot` from the GUI module. Absence from the API docs is rated under User docs |
| GUI | Partial | Reachable: `gui/analyze_block.py` `configure_hazard`. Options exposed, rare ones under "Advanced parameters", failures shown by `generic_message`. Missing: fits run on the GUI thread with a wait cursor, without progress or cancel (`ConfigHazard.run`). `fit_hazard` warnings go to the logger only, so a dropped covariate or poor convergence is invisible in the window. The results table does not record penalty, strata, query or origin. Rated from reading and offscreen tests; the window was not used by hand |
| Validation | Partial | Synthetic oracle: `tests/test_hazard.py` recovers HR 4 on simulated tables, finds a delay of 4 frames, and recovers the kill probability. Notebook `demos/synthetic_parameter_recovery.ipynb` (stored outputs, not re-executed) recovers delay 6. Null experiment through masks and neighborhood code: 0 of 40 seeds claim an effect (check N). The fit itself is lifelines. Missing: nothing checks replicates, a violated model assumption or the delay range beyond one seed and the notebook. No real-data comparison found in the repo (`demos/ADCC_analysis_demo.ipynb` does not use it) |
| Tests | Partial | On a copy of the working tree with `hazard.py` `94a889edea70`, outside the repo: `test_hazard.py`, `test_events.py` and `test_attraction.py` together 56 passed (Python 3.12, lifelines 0.29); `tests/gui/test_hazard_ui.py` all passed (Python 3.11, lifelines 0.30, PyQt5 offscreen). lifelines 0.30 is outside the `<0.30.0` pin in `requirements.txt`. CI at `59bc7c5` (run 39114832778) fails: see Test and CI state. No test reaches strata with a condition, a neighborhood missing from a position, the origin or penalty options through the window, or the encoding fallback when the reference well is not selected |
| User docs | Partial | How-to and settings exist and matched the code on the options checked (defaults, covariates, penalty, long table). Missing: `celldetective.hazard` is absent from `docs/source/API.rst`, which lists `events`, `neighborhood` and `attraction`. No figure for the lag scan, delay range or rates. No mention of the proportional-hazards assumption or of wells as replicates. Two passages mislead: see HAZ-2 and HAZ-4 |
| Changelog | Done | `CHANGELOG.md` [Unreleased] describes the features. The claims traced to code, including the penalty being a fixed weight: lifelines 0.29 multiplies by the row count and `fit_hazard` divides it back. The entries for the newer parts are uncommitted, like the code |

### Test and CI state
- CI run 39114832778 at `59bc7c5`: 28 tests fail on Windows Full 3.11 and 29 on Linux Full 3.11. The other Full jobs were cancelled, and the "Test GUI" step did not complete on any Full job. So CI has not exercised the hazard window at this commit.
- 28 of the failures are in `tests/test_data_cleaning_collapse.py` (`ValueError: numeric_only accepts only Boolean values`), not hazard code. CI installed pandas 3.0.6, and the fix is on `dev` only (see [Release 1.7.0](Release-1-7-0)).
- The 29th is hazard: `test_contact_independent_deaths_do_not` on Linux, `ci_lower` 1.30 where a value below 1 is expected. It passes on Windows in that run and passed locally, and it is not among the failures of the previous run (`4967a04`).
- That test asserts one seed of a roughly 7-event experiment. Check N finds no bias across seeds, so the test looks fragile rather than the model wrong. Why the same seed differs between platforms is not established.

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Library and GUI share one implementation | Neighborhoods | Consistent | `ConfigHazard` only calls `celldetective.hazard`, the state `f2ab728` brought to neighborhoods |
| Shared helpers | Survival | Consistent | Survival uses `contact_exposure` from `hazard.py`; both use `collapse_pairs_by_episode` and `ResultWindows` |
| Table columns read | Neighborhoods | Consistent | Reads `inclusive_count_` and `intermediate_count_`, and lists neighborhoods by the same prefix as `gui/survival_ui.py` |
| Window structure and rare options | Survival | Consistent | Same selection of wells and positions, query field and result windows; `CollapsibleFrame` for advanced options |
| Long computation and progress | Neighborhoods | Divergent | Neighborhoods run in `NeighborhoodProcess` with one `ProgressWindow` across a batch (`59bc7c5`). Hazard blocks the GUI thread, and its spin box allows a scan up to 1000 lags. Survival and `gui/spatial_ui.py` also block, but Survival is fast |
| Replicates and uncertainty | Survival, Attraction | Divergent | Survival shows curves per position and per well, and `attraction.per_condition` treats positions as replicates. `fit_hazard` pools all cells and its interval counts cells only (HAZ-1, check A) |
| Time axis | Survival | Divergent | Survival counts time since the reference (`switch_to_events`). `time_varying_table` keeps movie time, and "follow from" only delays entry. The same cells therefore have different baselines in the two windows. No rationale recorded; it may be deliberate |
| Events and units accepted | Survival | Minor drift | Survival also takes `t0` with `class`, pairs and encounters. Hazard takes `t_*` of single-cell populations only (`ConfigHazard.__init__`), so a population with only `t0` is refused. Any population with a `t_*` column works, with or without a neighborhood |
| Option and concept names | Survival | Minor drift | "follow from" against "time of reference"; "event" against "time of interest"; contact "episode" against "encounter". Event window defaults to 10 frames against 3; `max_gap` is exposed here but not there |
| Shared events | Survival | Minor drift | `split_shared_events` credits a shared death once. `episode_outcomes` counts it once per episode; the guide warns the view is descriptive |
| Meaning of "contact" | Neighborhoods | Minor drift | `in_contact` and `cumulative_contact` keep their names on a `circle` neighborhood, where they mean "within a distance", not touching |
| Errors and logging | Survival | Minor drift | Project logger and `generic_message`, no prints. Survival checks query columns first with a specific message; hazard reports a generic failure |
| Statistics reporting | Survival | Minor drift | Hazard gives 95% intervals, p and an `effect` label; Survival gives curves. Rates are per frame, where Survival is in minutes |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| HAZ-1 | Wells and positions are not treated as replicates: the interval of a hazard ratio counts cells | Comparing conditions, a natural difference between wells reads as an effect of the condition. With no real effect, 2 wells against 2 and moderate well-to-well variation, 34 of 100 runs claimed an effect (5 of 100 without that variation) | Repeat per well or per position and compare; want several wells per condition; treat the label as exploratory | `hazard.py` `fit_hazard`, check A | None |
| HAZ-2 | Association only, and reverse causation survives the "before the event" exposure | Effectors drawn to already dying cells look lethal: HR above 400 at lags 0 to 2 when deaths were independent of contact, in a deliberately extreme simulation. The lag scan then shows a false delay. The guide lists reverse causation as a bias of the simple analysis and implies this model avoids it | Perturb in sister wells (blocking antibody, targets alone), as the guide's note advises | `hazard.py` `time_varying_table`, check H | None |
| HAZ-3 | One hazard ratio assumes a constant multiplicative effect over the movie, and nothing tests it | A contact that kills only once mature, or an effect that fades, is reported as a single average without warning | Read the event rates by level, for example by `ongoing_contact` | `hazard.py` `fit_hazard`; no diagnostic there, and lifelines `CoxTimeVaryingFitter` has no `check_assumptions` | None |
| HAZ-4 | A well condition cannot be estimated with "baseline per" that well | The window returns "no clear effect": HR 1.00 [0.003, 296] with a true HR of 4. The guide's note suggests this combination for comparing sister wells | Leave "baseline per" at none for a condition covariate, or use "fit separately per" | `gui/hazard_ui.py` `ConfigHazard.run` has no guard, check B | None |
| HAZ-5 | Ratios per standard deviation, on by default, use the SD of each fit | Between conditions or neighborhoods they are not comparable. With an identical per-unit effect, per SD gave 1.41 and 2.03, per unit 1.41 and 1.27. The plot prints the SD only when all fits share it | Uncheck "hazard ratio per standard deviation" to compare between conditions; `in_contact` is binary and unaffected | `hazard.py` `fit_hazard` `standardize`, check D | None |
| HAZ-6 | The lag scan reports the highest of many fits, uncorrected | A "peak" can appear with no effect: 11 of 60 null scans over 13 lags marked one, at scattered lags (2 of 60 at lag 0 alone). A marked peak is not by itself evidence of a delay | Require a smooth rise, agreement across neighborhoods and repeats | `hazard.py` `peak_lag`, check F | None |
| HAZ-7 | Each lag drops the first frames of every cell, so a scan compares different cells | In short movies later lags rest on fewer cells: 100 cells and 64 deaths at lag 0, 58 and 22 at lag 12, for 20 frames. Early deaths leave first | Keep the longest lag well below the movie length; `fit_delay_range` fits all ranges on one common set | `hazard.py` `time_varying_table`, check F | None |
| HAZ-8 | Any missing neighbor count becomes 0: a position without the neighborhood counts as never in contact | Computing it on some positions only weakens the effect without warning: HR 2.73 against 3.54 | Compute neighborhoods on every selected position, or select only those | `hazard.py` `time_varying_table`, check C | None |
| HAZ-9 | Frames missing from a track count as no contact, and they reset `ongoing_contact` | Tracking gaps dilute the effect, mildly at 20% of frames missing: HR 3.15 against 3.67. Gaps coinciding with contacts were not tested and may do more | Check tracks; look at the long table | `tests/test_hazard.py` `test_long_table_units_origin_and_exclusions`, check I | None |
| HAZ-10 | Not interpretable when few cells have the event during the movie | With about 7 deaths per position, intervals reached 0.44 to 25.5; "no clear effect" then means "cannot tell", not "no effect" | Check `n_events`; pool more positions | `hazard.py` `fit_hazard`, check N | None |
| HAZ-11 | When every event happens in contact, the ratio is set by the penalty rather than by the data | The same data gave HR 221, 57 and 18 at penalties 0.1, 0.5 and 2. Apart from this the default 0.5 barely moves a ratio (median 5.74 against 6.24, true 6) | Report that all events were in contact, not the value; add a control with deaths out of contact | `hazard.py` `fit_hazard`, check E | None |
| HAZ-12 | Contact history starts at the first frame seen | Cells present at the start or entering later had unseen contacts, so `cumulative_contact` is a lower bound. "follow from" does not restart it | Prefer per-frame covariates when cells enter late | `tests/test_hazard.py` `test_long_table_units_origin_and_exclusions` | None |
| HAZ-13 | `contact_<channel>_mean` is not tied to a neighborhood | In a sweep over distances, every fit uses the same column, measured at the last distance in contact, so the sweep says nothing about intensity at each distance | Compute one distance when using contact-site intensities | `neighborhood.py` `mask_contact_neighborhood`, `gui/hazard_ui.py` `fill_options` | None |
| HAZ-14 | Event rates compare each covariate alone, and the excess assumes independent causes | The "probability that a frame of contact kills" is not adjusted for other covariates and depends on the frame interval. The Wilson interval of `rate` treats frames as independent. A killed cell not yet seen dead still counts as at risk, which the notebook notes shifts rates with long delays | Compare with the Cox fit; rely on the resampled excess interval | `hazard.py` `event_rates`, notebook section 7 | None |
| HAZ-15 | The delay range always returns a best range, and it is limited in scope | With no effect it still gave best [12, 12], though its region spans all ranges and its HR crosses 1. It uses one contact covariate of the first neighborhood and ignores other covariates. Suspected: the 95% region relies on a likelihood-ratio approximation that may not hold for discrete ranges; coverage was not measured | Read the hazard ratio and the width of the region before the range | `hazard.py` `fit_delay_range`, `delay_range`, check G | None |
| HAZ-16 | Scans block the window, and the delay range grows with the square of the lag | 91 fits took 36 s on 300 cells over 60 frames at 12 lags; 30 lags means 496 fits, around 3 minutes by extrapolation, with no cancel | Keep scans short; use the library for long ones | `gui/hazard_ui.py` `ConfigHazard.run_lag_scan`, check G | None |
| HAZ-17 | `log10(1 + concentration)` depends on the unit of the concentration | The same doses in pM and nM give different curve shapes, hence different ratios | Use the "each vs" encoding with few doses | `hazard.py` `condition_covariates`, `encode_conditions` | None |
| HAZ-18 | Suspected: cells lost from tracking or leaving the field are treated as uninformative censoring | If dying cells are lost more often (fragmenting masks), deaths are undercounted and the hazard biased. Not tested | Compare with annotated deaths on a sample | `hazard.py` `time_varying_table` | None |
| HAZ-19 | Cells whose event happened before they were followed (`class_death` = 2) are left out | Results describe cells alive when follow-up starts, not the whole population: cells that died before the first frame do not count | None | `hazard.py` `time_varying_table`; guide, "The long table" | None |

## Remaining work
In order:

1. Commit the working-tree development. Until then the lag scan, delay range and event rates exist on one machine only.
2. Get CI green at the branch head: merge the `numeric_only` fix from `dev` so that "Test GUI" runs, and replace the single-seed null assertion with one over several seeds or a stored table.
3. Refuse or warn on a condition covariate combined with a baseline on the same well or position (HAZ-4), and correct the note in the guide.
4. Decide how replicates enter the intervals (HAZ-1). One candidate is resampling positions or wells, as `attraction.per_condition` treats them. Add a calibration test with between-well variation.
5. Show `fit_hazard` warnings in the window, and warn when a neighborhood column is missing from a selected position (HAZ-8).
6. Make ratios comparable across a split (HAZ-5): one SD across fits, or per unit by default when splitting.
7. Put lag scans and delay ranges behind `ProgressWindow` with cancel, as neighborhoods do.
8. Add a proportional-hazards diagnostic (HAZ-3) and a false-peak guard or a common cohort for the scan (HAZ-6, HAZ-7).
9. Record the options used with each result table.
10. Docs pass by `documentation-writer`: add `celldetective.hazard` to `API.rst`, figures for the lag scan and rates, the model assumptions, and the reverse-causation wording (HAZ-2).
11. Validate on a real experiment with a known perturbation.
12. Record the movie-time clock and the other deliberate choices as `Decision-` pages once the reasons are stated.

## Checks run
Run on the copies listed above, outside the repo. Tables are simulated with contact switching on and off (on 0.1, off 0.25 per frame) and a per-frame death chance `h0 * exp(beta * contact)`. Fits use penalty 0.5, like the window. Small simulations indicate size and direction; they are not calibrated estimates.

| Check | Set-up | Result |
|---|---|---|
| A | No drug effect, 2 wells against 2, 60 cells over 60 frames per well, `h0` 0.01 with log SD 0.5 between wells, 100 runs | 34 of 100 claim an effect; 5 of 100 without between-well variation |
| B | True HR 4 by condition, 4 wells of 80 cells | Without strata 3.93 [2.79, 5.54]; `strata=["well"]` 1.00 [0.003, 296]; unpenalized 3.39 [0, inf] |
| C | True HR 4, 2 positions of 150 cells, count column NaN in one | 3.54 [2.66, 4.72] against 2.73 [2.02, 3.70] |
| D | A measurement with SD 1 or 3 by condition, same per-unit effect | Per SD 1.41 and 2.03; per unit 1.41 and 1.27 |
| E | Few events: 40 cells over 40 frames, true HR 6, 149 runs. Separation: 12 events all in contact | Median 6.24 free, 5.74 penalized, coverage 0.96. Separation HR 221, 57, 18 at penalty 0.1, 0.5, 2 |
| F | Null, 120 cells over 60 frames, lags 0 to 12, 60 scans. Short movie: 100 cells, 20 frames | 11 of 60 mark a peak; 2 of 60 at lag 0. Cohort 100 cells and 64 deaths down to 58 and 22 |
| G | Null, 300 cells over 60 frames, `fit_delay_range` up to 12 | Best [12, 12], HR 1.35 [0.90, 2.02], region spans 0 to 12; 91 fits in 36 s; one table and fit 0.54 s |
| H | Deaths independent of contact, all dying cells in contact for the 3 frames before death | HR about 434 at lags 0 to 2, 0.89 at lag 3 |
| I | True HR 4, 20% of inner frames removed at random from tracks | 3.67 against 3.15 |
| N | `simulate_interactions` with `background_death=0.01` (16 targets, 16 effectors, 60 frames), masks and contact neighborhood, seeds 0 to 39 | 0 of 40 claim an effect; median HR 0.93; 82 of 289 deaths in contact, with 27% of frames in contact |

## Not assessed
- Real experiments.
- Using the window by hand. GUI tests ran offscreen with display functions stubbed.
- Whether the tooltip and figure callouts in the guide match the current window.
- Memory on large experiments.

## Related
[Release 1.7.0](Release-1-7-0), [Contact survival](Feature-Contact-survival), [Attraction tests](Feature-Attraction-tests), [Neighborhood unification](Feature-Neighborhood-unification), [Synthetic experiments](Feature-Synthetic-experiments).

Commit `e935e05` introduces the feature and states what it does, not why the alternatives lost. Siblings compared: `celldetective/events.py` with `gui/survival_ui.py`, `celldetective/neighborhood.py` with `processes/compute_neighborhood.py`, and `celldetective/attraction.py` with `gui/spatial_ui.py`.
