| Field | Value |
|---|---|
| Type | Concept |
| Status | Exploring |
| Updated | 2026-11-12 |
| Verified at | `5a74d5b7+dirty` on `feat/contact-hazard-synthetic`, 2026-11-12 |

**Nothing is decided, and nothing is planned yet.** The maintainer wants this module anticipated for
later (2026-11-12). This page records why it is needed, what it must read, and the options, so that
the comparisons built now ([Comparing curves](Concept-Comparing-curves)) produce what it will need.

## Problem
In the usual design, stated by the maintainer, an experiment has up to 6 wells with one condition each,
and 3 to 9 positions per well. Inside one experiment a condition cannot be told from its well, so no
test there can conclude on a condition ([Comparing curves](Concept-Comparing-curves): with moderate
variation between wells, a test on positions claims an effect in 47% of null runs).

Biologists already repeat experiments on other days. Those repeats are the replicates that separate a
condition from its well, but celldetective opens one experiment folder at a time, so the comparison
across days is done by hand, outside the software, or not at all.

## What it would read
One row per well and experiment, as written by each comparison window (recommendation 4 of
[Comparing curves](Concept-Comparing-curves)): experiment, well, condition metadata, unit, numbers of
positions and cells, estimate (RMST in minutes, a signal response, later a hazard ratio or an attraction
statistic), its standard error, and the settings used (τ, windows).

Two ways to get these rows:
- **From exported tables:** each experiment is analysed in its own window and exports its table; the
  module reads several. Simple, but the settings can drift between experiments.
- **From the experiment folders:** the module opens several folders and recomputes the same summary with
  the same settings for all. `celldetective/utils/data_loaders.py` `load_experiment_tables` already reads
  one experiment's tables. Safer, more work.

## Methods
In every case each experiment first gives its own effect, a difference **inside** the experiment (well B
minus control well A, same day, same plate). Day-to-day shifts in rates or intensity scales then cancel,
which matters for signals, whose intensity units are not comparable between days.

### M-A: paired test on per-experiment differences
One difference per experiment, a one-sample t-test against 0 (or a sign-flip permutation test, exact
but limited to p ≥ 1/2^(n−1)). Simulation (one well per condition, 6 positions, day SD 0.3, well SD
0.3): calibrated (0.05 at 3 and 5 experiments), power 0.17 with 3 experiments and 0.38 with 5 at a
hazard ratio of 1.5. Simple to explain; ignores how precise each experiment is.

### M-B: random-effects meta-analysis
Combines the per-experiment estimates weighted by their standard errors, with a between-experiment
variance (DerSimonian-Laird or REML). With 3 to 5 experiments the Hartung-Knapp adjustment of the
interval is needed, otherwise the interval is too narrow. Gives a pooled effect, its interval, the
heterogeneity (τ², I²) and the usual forest plot. More informative than M-A; the heterogeneity estimate
is unreliable with few experiments, and that must be shown. Can be written with numpy and scipy, or
with statsmodels (`statsmodels.stats.meta_analysis`), which is not a dependency today.

### M-C: pool all cells, stratified by experiment
Stratified log-rank, or Cox with `strata=experiment` and errors clustered by well. Uses all the data, but
the clustered errors need many wells (tens), which this design does not give. Not recommended here.

## Where it would live
- **Library:** a module of its own (for example `celldetective/meta.py`), importable without Qt, taking
  the rows above. Testable on simulated experiments like the rest.
- **GUI:** the start window already has a **Plugins** menu (`gui/InitWindow.py` `_create_menu_bar`),
  holding "Correct a segmentation annotation", a tool that is not tied to an experiment either. A
  "Combine experiments" entry there fits the maintainer's idea of a module opened at startup, without
  any plugin machinery: celldetective has no discovery of external plugins today (`setup.py` declares
  only the `console_scripts` entry point). A separately installed plugin would need an entry-point
  group first; that is only worth it if the module should ship outside the main package.

## Recommendation
A recommendation, not a decision. Fix the per-well table format now, inside the comparison work. When
the module is built: read exported tables first, show every experiment's estimate in a forest plot,
report M-A as the test and M-B (with Hartung-Knapp) as the pooled estimate, and refuse a condition-level
result with fewer than 3 experiments, showing the estimates only.

## Open questions
- **Matching conditions across experiments:** wells are labelled from each experiment's `config.ini`
  (antibody, concentration, cell type, agent). Are labels consistent enough between experiments to match
  automatically, or should the user map them in a table? Maintainer.
- **Control well:** is there always a control in each experiment to take differences against?
- **Common settings:** RMST needs one τ for all experiments, so movies of different lengths limit it to
  the shortest. Frame intervals may differ: estimates must be in minutes.
- **Which estimates first:** survival RMST and signal response, or also hazard ratios and attraction
  statistics?
- **Packaging:** built into the package under the Plugins menu, or a separate plugin?

## Related
[Comparing curves](Concept-Comparing-curves), [Population plots](Feature-Population-plots),
[Hazard model](Feature-Hazard-model) (HAZ-1), [Attraction tests](Feature-Attraction-tests),
[Experiment projects](Feature-Experiment-projects).
