| Field | Value |
|---|---|
| Type | Concept |
| Status | Exploring |
| Updated | 2026-11-02 |
| Verified at | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-02 |

**Nothing is decided.** The maintainer is still thinking this through. The options and
the recommendation below are input for that, not a plan.

Everything here comes from reading the code. No experiment with three populations was
run, so "generic" below means the code path looks generic, not that it was seen working.
`spatial_ui.py`, `hazard_ui.py`, `hazard.py`, `survival_ui.py` and `attraction.py` were
read with uncommitted changes.

## Problem
The project gives two different answers on how many populations it supports:

- The README lists "up to two populations of interest".
- The new-experiment window has an "Add a cell population" button
  (`gui/configure_new_exp.py`, `add_custom_population`, from `572f941`, March 2025),
  with no upper limit and no warning.

So a biologist can create a third population today, and gets no signal about which
steps are safe. That silence matters most for someone working only in the GUI, who
can't tell a wrong neighbor assignment from a right one by reading code.

"More than two" could mean three different things:

1. **Independent populations:** each one segmented, tracked and measured on its own.
2. **Pairwise interactions among N:** A-B, A-C and B-C, each analyzed as a pair.
3. **Higher-order interactions:** for example, a cell touching an A and a B at the same
   time, or the effects of A and B contacts estimated jointly.

Illustrative scenario, not a recorded request: targets with two effector types, asking
whether the killing depends on which effector touches the target. A search of the
GitHub issues for "population" found no request for this.

## What exists today
| Area | State from reading the code | Evidence |
|---|---|---|
| Experiment config | Any number of names | `utils/experiment.py` `get_experiment_populations`; `[Populations]` in `config.ini` |
| Control panel | One panel per population | `gui/control_panel.py`, `ProcessPanel(self, pop) for pop in self.populations` |
| GUI segment, track, measure, events | Generic path for other names | `processes/segment_cells.py` uses `labels_<mode>`; `processes/track_cells.py`, `measure_cells.py`, `detect_events.py`: `else` branch uses `labels_<name>`, `trajectories_<name>.csv` |
| Library segment, track, measure | **Rejects other names** | `scripts/track_cells.py`, `measure_cells.py`, `segment_cells.py`, `segment_cells_thresholds.py` limit `--mode` `choices` to target(s) and effector(s), and `track_at_position`, `measure_at_position`, `segment_at_position` and `segment_from_threshold_at_position` call them, so the `else` branches in those scripts are unreachable |
| Neighborhoods | One pair at a time, any names | `gui/settings/_settings_neighborhood.py` fills the combo boxes from the population list; `neighborhood.py` `_population_column` writes `neighborhood_(A-B)_...` |
| Pair table | Pairwise, with named populations | `reference_population` and `neighbor_population` columns in `trajectories_pairs.csv`; `scripts/measure_relative.py` reads the population list |
| Decoding neighborhood names | **Breaks on some names** | See below |
| Old columns without `(A-B)` | **Assumes targets and effectors** | `relative_measurements.py` `extract_neighborhood_settings` falls back to self; `neighborhood.py` `extract_neighborhood_in_pair_table` falls back to effectors; `gui/tableUI.py` leaves the neighbor unset for another name |
| Survival, hazard, spatial windows | Read the population list | `gui/survival_ui.py`, `gui/hazard_ui.py`, `gui/spatial_ui.py` |
| Models | Bundled families are targets, effectors, generic | `celldetective/models/`; `utils/model_getters.py` `get_segmentation_models_list` creates a `segmentation_<name>` folder inside the package for a new name |
| Tests and simulator | **Two populations only** | `tests/test_neighborhood_configurations.py` `POPULATIONS`; `utils/synthetic_interactions.py`; a search found no test with three. `tests/gui/test_plot_widgets.py` uses other names (`cells`, `nuclei`), still two |
| User docs | No limit stated, except the README | `docs/source/reference/settings.rst` `[Populations]` |

**The naming problem.** `check_population_name` only refuses spaces, but neighborhood
columns are decoded by string matching:

- `split("-")[-1]` (`extract_neighborhood_settings`, `extract_neighborhood_in_pair_table`,
  `gui/tableUI.py`) reads a neighbor called `cd8-t` as `t`.
- `gui/pair_event_annotator.py` `set_reference_and_neighbor_populations` splits the same
  text on `-` and would read a reference called `cd8-t` as `cd8`.
- In `extract_neighborhood_settings`, `"self" in neigh_string` and `split("circle_")` or
  `split("contact_")` search the whole column name, so a population whose name contains
  `self`, `circle_` or `contact_` can be misread.

This already applies to any custom name, including in an experiment with two populations.

## Constraints
- **GUI first:** users don't code, so a limit has to be visible in the window, and a
  failure has to name the problem.
- **Existing data:** experiments on disk use `labels_<name>`, `trajectories_<name>.csv`
  and the current column names, with `target` and `targets` as aliases. Any change of
  encoding needs a way to read them.
- **Custom names already ship:** `572f941` is in the history of `v1.4.1`, so removing
  the button could strand experiments.
- **One implementation:** new work should not add another split between the GUI and
  the library, see [Decision-0001](Decision-0001-One-neighborhood-implementation).

Cost labels below are rough estimates from reading the code, not measured.

## Options
### Option A: do nothing
Keep the current state.

- **Touches:** nothing.
- **Cost:** none.
- **Risk:** the README and the GUI keep disagreeing, and the naming problem can keep
  producing wrong assignments without an error. A live choice only if almost nobody
  uses custom populations, which is unknown.

### Option B: state the limit
Say what is supported: two interacting populations with free names, and anything more
at the user's own risk. Show this next to the "Add a cell population" button.

- **Touches:** `README.md`, `docs/source/reference/settings.rst` (through
  `documentation-writer`), `gui/configure_new_exp.py`.
- **Cost:** small.
- **Risk:** low. It does not help anyone who needs a third population, and the naming
  problem still needs fixing separately.

### Option C: support pairwise analysis among N populations
Make meanings 1 and 2 above a tested promise. The analysis stays pairwise, so
biologists learn no new concept.

- **Touches:**
  - name rules in `check_population_name`, or a sturdier way to decode columns;
  - `choices` in the four `scripts/`;
  - the fallbacks for old columns in `relative_measurements.py`, `neighborhood.py` and
    `gui/tableUI.py`;
  - a third population in `utils/synthetic_interactions.py`, and in
    `tests/test_neighborhood_configurations.py` and its oracle;
  - possibly one helper for the repeated target, effector, other branches in `utils/`,
    `processes/`, `scripts/` and `napari/`.
- **Cost:** medium. Most of it is the simulator and the tests, not the features.
- **Risk:** medium. Three populations allow 9 ordered pairs including self pairs, so
  tables gain many columns and the windows' lists get long. Whether that stays usable
  was not assessed.

### Option D: add higher-order interactions on top of C
Add meaning 3, such as "in contact with A and B at once" as a measurement, or a joint
model of the contacts from several populations.

- **Touches:**
  - the pair table, which has one reference and one neighbor per row, so there is no
    data model for a triple (`relative_measurements.py`);
  - `hazard.py` `time_varying_table`, which takes one `neighborhood` per fit, although
    other columns can be added through `extra_covariates`, which may already give part
    of a joint model (not tried);
  - `attraction.py`, which tests a reference against one moving population;
  - new GUI for all of this.
- **Cost:** large.
- **Risk:** high, and scientific as well as technical: correlated exposures are harder
  to interpret, and the window would have to guard against misreading. It needs a
  concrete biological question first.

## Recommendation
Non-binding, for the maintainer to accept or reject.

1. Whichever option is chosen, deal with the naming problem, since it affects today's
   custom populations. How to do that is an open question below.
2. Before choosing, run one synthetic three-population experiment through the GUI from
   start to finish. It is cheap, and it replaces this page's reading of the code with
   evidence.
3. Lean towards **B now, and C if there is a real user need**. C gives biologists more
   without a new concept, but its cost is hard to justify with nobody waiting for it.
4. Leave **D** aside until someone brings a specific question.

## Open questions
For the maintainer:

- Who is asking? Is there a lab or dataset that needs a third population, and does it
  need meaning 1, 2 or 3?
- Do people already use custom names, and do any contain `-`, `self`, `circle_` or
  `contact_`? This decides whether refusing such names is enough, or whether existing
  columns must be decoded differently.
- Should the library's refusal of other names be treated as a bug regardless of this
  concept?
- Should `target` and `effector` stay special names, or become ordinary ones?

For a test run:

- Do the steps marked generic really work with three populations, including the
  annotators and viewers, which were only skimmed here?
- Are tables with neighborhoods for several partners still usable, and is their size or
  speed a problem?

## Related
- [Decision-0001](Decision-0001-One-neighborhood-implementation)
- `572f941`: the commit that added custom populations
