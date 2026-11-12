| Field | Value |
|---|---|
| Type | Concept |
| Status | Accepted |
| Updated | 2026-11-12 |
| Verified at | `5a74d5b7+dirty` on `feat/contact-hazard-synthetic`, 2026-11-12 |

**Decided on 2026-11-12, more simply than recommended below:** log-rank p-values on pooled cells for survival,
the table explorer's tests on a per-cell response for signals, and a band of signals that can be the interval
of the mean over cells. See
[Decision 0043](Decision-0043-Curves-are-tested-on-pooled-cells). This page keeps the analysis that led there.
It answers [PLT-1](Feature-Population-plots).

What was read: `celldetective/events.py` `compute_survival`, `gui/survival_ui.py`
`compute_survival_functions`, `gui/generic_signal_plot.py` `SurvivalPlotWidget` and `plot_line`,
`gui/plot_signals_ui.py` `compute_signal_functions`, `signals.py` `mean_signal`, `attraction.py`
`per_condition`. `survival_ui.py`, `generic_signal_plot.py` and `events.py` had uncommitted changes.
The numbers below come from simulations written for this page (not in the repo); their parameters,
especially the size of the variation between wells, are assumptions and not measured on real data.

## Problem
A biologist compares two wells by looking at whether the bands overlap. That reading is wrong in both
directions: overlapping 95% bands can hide a real difference, and separate bands can come from wells
that differ for reasons unrelated to the condition.

The two windows need different tools, because their data differ:

| | Survival | Synchronised signals |
|---|---|---|
| Per cell | one duration, possibly censored | a series of values over time, with gaps |
| Band shown | 95% interval of Kaplan-Meier, counting cells | standard deviation across cells (`mean_signal` `std_signal`), not an interval of the mean |
| Natural question | does the event come sooner in A than in B? | does the response differ between A and B, and when? |

### The question under both: what is a replicate?
Every test needs independent units. In celldetective the cells of a well share their well: seeding,
effector-to-target ratio, drug dilution, focus. Positions are fields of one well. Wells carry the
condition (`collect_experiment_metadata`: antibody, concentration, cell type, agent).

Simulation (survival, no true effect, 3 positions of 60 cells per well, exponential events with about
half the cells dying in 100 frames, 400 runs each, share of runs with p < 0.05):

| Design | Well variation (SD of log hazard) | Log-rank on pooled cells | RMST per position, Welch test | RMST per well, Welch test |
|---|---|---|---|---|
| 1 well per condition | none | 0.04 | 0.05 | impossible |
| 1 well per condition | 0.3 | **0.54** | **0.25** | impossible |
| 3 wells per condition | none | 0.05 | 0.07 | 0.04 |
| 3 wells per condition | 0.3 | **0.54** | **0.22** | 0.05 |

Power at a true hazard ratio of 1.5, 3 wells per condition: 1.00, 0.99 and 0.87 without well
variation; 0.83, 0.57 and 0.14 with SD 0.3.

What this says:
- A log-rank test on pooled cells is exact when cells are the only source of variation. As soon as
  wells differ, it answers "do these two wells differ?", not "does the condition matter?", and claims
  an effect in about half of null experiments here.
- Positions as replicates (the convention of `attraction.per_condition`) halve the problem but keep it,
  since they share their well.
- Wells as replicates are calibrated, at the price of power: a real but moderate effect needs several
  wells per condition, or several experiments.
- With one well per condition, no test can separate the condition from its well. This is a design
  limit, not a software one, and the window should say so rather than return a p-value.

### The usual design, and what it allows
Stated by the maintainer (2026-11-12): **up to 6 wells per experiment, one condition each, rarely more
than one well per condition, and 3 to 9 positions per well.**

So inside one experiment the well and the condition are the same thing, and wells as replicates (the
calibrated column above) are almost never available. The replicate that can separate a condition from
its well is the **experiment**: the same conditions repeated on another day. Simulation of that design
(one well per condition, 6 positions of 60 cells, a day effect shared by the wells of an experiment
(SD 0.3), a well effect of SD 0 or 0.3, 400 runs each):

| Well variation | True HR | One experiment: RMST per position, Welch | Across experiments: paired test on per-experiment RMST differences, 3 experiments | Same, 5 experiments |
|---|---|---|---|---|
| none | 1 | 0.04 | 0.05 | 0.04 |
| none | 1.5 | 0.75 | 0.70 | 1.00 |
| 0.3 | 1 | **0.47** | 0.05 | 0.05 |
| 0.3 | 1.5 | 0.67 | 0.17 | 0.38 |

Inside one experiment, positions claim an effect in about half of null runs as soon as wells differ,
even with 6 positions. Across experiments, each experiment gives one difference between its two wells,
and a paired test on those differences is calibrated whatever the well and day effects; its power grows
with the number of experiments, not of cells. That is the case for the cross-experiment module in
[Meta-analysis across experiments](Concept-Meta-analysis-across-experiments).

The same holds for the [Hazard model](Feature-Hazard-model) (HAZ-1, 34 of 100 null runs).

## Constraints
- Users work in the GUI and will read any p-value printed as a verdict. A test must name its unit
  ("cells", "positions", "wells") next to the result.
- Survival already handles censoring, weights (`share`, fractional), an exposure clock and pairs or
  encounters (`compute_survival`). A test must accept the same durations, or refuse the cases it cannot
  handle.
- lifelines is pinned `<0.30.0`; `logrank_test`, `multivariate_logrank_test`,
  `survival_difference_at_fixed_point_in_time_test` and `restricted_mean_survival_time` exist in 0.29.
  scipy is already a dependency. No new dependency is needed for the recommendations below.
- The windows compare any selected wells; with k wells there are k(k-1)/2 pairs, so multiplicity has to
  be handled.

## Survival: options

### S-A: log-rank between selected curves, on cells
`lifelines.statistics.logrank_test` (two curves) or `multivariate_logrank_test` (k curves) on the
durations and events `compute_survival` already builds.
- Cost: small. `compute_survival` returns a fitted `KaplanMeierFitter`; the durations and events are
  in `durations` and `event_observed` of the fitter, so a test can run from the stored fits.
- Correct for: comparing two positions or two wells **as such**, and for a single experiment with cells
  as the only interest (e.g. two populations in the same field).
- Wrong for: concluding on a condition (table above).
- Limits: low power when curves cross (the log-rank weights all times alike and assumes roughly
  proportional hazards). With fractional `share` weights the variance is approximate; lifelines warns.
  With the exposure clock the test compares exposure-to-event, which is valid but must be labelled.

### S-B: per-replicate summary, then a test between conditions
For each replicate (position or well), compute one number from its Kaplan-Meier curve, then compare
conditions on those numbers.
- Summary: **restricted mean survival time** (RMST) up to a horizon τ, the area under the curve up to
  τ, in minutes. It needs no proportional hazards, handles censoring, is defined even when fewer than
  half the cells die (unlike the median, which `qth_survival_times` returns as infinity), and reads
  directly: "on average a cell survived 12 min longer over the first 4 h". Survival at a fixed time is
  the simpler alternative already offered in the export table.
- τ must be shared by all replicates and not beyond the shortest follow-up, otherwise the tail is
  extrapolated: default to the shortest observed follow-up, editable.
- Test: Welch t-test on replicate RMST, with the difference and its 95% interval. With fewer than 3
  replicates per group, report the values without a p-value. A permutation test is exact but cannot
  reach p < 0.05 with 3 vs 3 (20 arrangements, smallest two-sided p 0.1), so Welch is the practical
  default.
- Cost: moderate. `lifelines.utils.restricted_mean_survival_time` on each stored fit, a choice of unit
  and τ, a results table. `assemble_survival_data` already loops over positions or wells and could add
  RMST to the export.

### S-C: stratified log-rank or Cox with cluster-robust errors
Pool cells, stratify by experiment or cluster by well (`CoxPHFitter(cluster_col=...)`).
- Correct in principle, but the sandwich variance needs many clusters (commonly 20 or more) and a single
  experiment rarely has them. Not recommended for the GUI now; the hazard model is the place for it.

### S-D: do nothing, document
Explain in the guide why overlapping bands are not a test, and point to the export. Leaves PLT-1 open.

## Synchronised signals: options

The pointwise view invites a t-test at each frame. That is wrong twice: tens of frames give tens of
tests (false "significant" frames are expected), and frames of one cell are correlated, so neighbours
are not independent evidence.

Simulation (no true effect unless stated, 2 conditions × 3 wells × 3 positions × 20 cells, 41 frames,
autocorrelated noise per cell (AR(1), 0.8), the response window is 8 frames after the event, 100 runs each,
100 permutations; share of runs claiming a difference):

| Well variation | True effect | Any frame p < 0.05, cells | Cluster permutation, cells | Cluster permutation, positions | Window summary (T-A), positions |
|---|---|---|---|---|---|
| none | none | **0.69** | 0.00 | 0.01 | 0.06 |
| none | 1 SD | 1.00 | 1.00 | 1.00 | 1.00 |
| smooth curve per well, SD 0.5 | none | **0.98** | **0.87** | **0.33** | **0.14** |
| smooth curve per well, SD 0.5 | 1 SD | 1.00 | 1.00 | 0.51 | 0.96 |

- Testing frame by frame finds a "difference" in 69% of null experiments even when cells are the only
  source of variation.
- Cluster permutation fixes the multiplicity (0 and 1 of 100 here, below the nominal 5% with only 100
  runs), but not the replicate problem: with variation between wells, permuting cells claims an effect
  in 87% of null runs.
- As for survival, positions reduce but do not remove the excess when wells vary; wells were not
  simulated as the unit here.

### T-A: response summary per cell, aggregated per replicate
The user picks a baseline window before the event and a response window after it (e.g. −10 to 0 and
0 to +10 frames). Each cell gives one number: mean in the response window minus mean in its baseline.
Cells are averaged per replicate, and conditions compared on replicates with a Welch test, as in S-B.
- Answers the usual biological question ("does the calcium rise more in A?") with one test.
- Within one condition, "is there a response at all?" is a one-sample test of replicate values against
  0, not a test on cells.
- A cell enters a window only if observed over most of it; the count of cells kept must be shown, since
  requiring long observation selects cells (see PLT-5).
- Cost: moderate. `mean_signal(..., return_matrix=True)` already returns the aligned matrix per position
  and per well (`compute_signal_functions`), so the windows can be read off it.

### T-B: cluster-based permutation test over time
Compute a statistic at every frame, group consecutive frames above a threshold into clusters, and
compare the largest cluster with its distribution under permutation of the group labels (Maris and
Oostenveld 2007, the standard in EEG and calcium imaging). It controls the error over the whole trace
and returns the time windows where the curves differ, without choosing windows beforehand.
- Permuting cells: valid when cells are the unit (one well vs one well, as such), wrong for conditions.
- Permuting replicates: valid for conditions, but needs enough replicates: 3 positions against 3 allow
  only 20 arrangements.
- Cost: higher (permutations over matrices, a progress indication for large data), and harder to explain
  in the GUI.

### T-C: honest bands only
Replace the SD band by a 95% interval of the mean across replicates (or a simultaneous bootstrap band).
Makes the picture honest without a test. Cheap, and useful whatever else is chosen.

### T-D: mixed models or GAMs
Statistically the most complete (random effects for well and cell, smooth time). Needs statsmodels or
R, and expertise to check. Out of scope for the GUI; the export is the path.

## Recommendation
A recommendation, not a decision. Revised on 2026-11-12 after the design above was stated.

1. **Inside one experiment, the window tests wells, and says so.** Every result reads "well B against
   well A", never "condition B against condition A", with a short note: "one well per condition: this
   cannot tell the condition from its well; repeat the experiment and combine with the meta-analysis".
   The unit is chosen by the user and printed next to the result:
   - **positions** (default; 3 to 9 per well is enough for a Welch test): asks whether the wells differ
     more than their fields do. This is the convention of `attraction.per_condition`;
   - **cells**: asks whether these two groups of cells differ, for comparisons inside a field or a well
     (two populations, two classes);
   - **wells**: offered only when a condition has at least 2 wells.
2. **Survival:** S-B (RMST per position, Welch, difference in minutes with its interval) as the main
   result, and S-A (log-rank) when the unit is cells. Comparisons against a reference well chosen by the
   user, with Holm correction across the other wells (up to 5 tests).
3. **Signals:** T-C first (an interval of the mean across positions instead of the SD across cells,
   cheap and fixes the misleading band), then T-A (window summary per position). T-B later, if asked.
4. **Every comparison writes one row per well** (experiment, well, condition metadata, unit, number of
   positions and cells, estimate and its standard error, τ or windows used). This table is what the
   [cross-experiment module](Concept-Meta-analysis-across-experiments) reads, so it is fixed now even if
   that module comes later.
5. Put the computations in the library (`celldetective/events.py` for survival, `signals.py` for
   signals), importable without Qt, as the hazard model does, and test them on simulated data for
   calibration (null: rejection near 5%) and power.

## Open questions
- ~~Typical design~~: answered, see above.
- ~~Pooling experiments~~: wanted later, as a separate module: see
  [Meta-analysis across experiments](Concept-Meta-analysis-across-experiments).
- **Wording in the window:** is "well B against well A" with the note acceptable to users, or will it be
  read as a condition result anyway? Maintainer.
- **Variation between wells:** the simulations assume a log-hazard SD of 0.3 between wells. A real
  experiment with several wells per condition would measure it. Maintainer or data.
- **Class 1 cells in synchronised signals:** cells without the event have no event time to align on. How
  `mean_signal` aligns them with `class_value=[1]` was not checked, and it matters for any comparison of
  "event" against "no event".
- **Fractional weights:** whether to refuse the log-rank when `share` splits events, or accept its
  approximate variance with a warning.

## Related
[Population plots](Feature-Population-plots) (PLT-1, PLT-2, PLT-5), [Hazard model](Feature-Hazard-model)
(HAZ-1), [Contact survival](Feature-Contact-survival), [Attraction tests](Feature-Attraction-tests),
[Meta-analysis across experiments](Concept-Meta-analysis-across-experiments).
