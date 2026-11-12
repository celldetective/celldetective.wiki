| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-12 |
| Rationale source | Mixed |
| Code | `celldetective/comparisons.py` (`pairwise_logrank`, `signal_responses`, `compare_responses`), `celldetective/gui/comparison_ui.py`, `celldetective/gui/tableUI.py` (`TWO_SAMPLE_TESTS`, `PivotTableUI`), `celldetective/utils/stats.py` (`test_2samp_generic`, `cliffs_delta`), `celldetective/gui/generic_signal_plot.py` (`signal_band`, `SignalPlotWidget`) |

## Context
The survival and synchronised-signal windows had no test between curves ([PLT-1](Feature-Population-plots)).
[Comparing curves](Concept-Comparing-curves) proposed letting the user choose the unit (cells, positions or
wells), with a Welch test on per-position summaries as the default. In the usual design, stated by the
maintainer, each condition has one well with 3 to 9 positions.

## Decision
Inside one experiment, curves are tested on the cells of each well pooled, and the result is labelled as a
comparison of wells:
- survival: pairwise log-rank p-values, Holm-adjusted, and nothing else;
- signals: a response per cell (mean after minus mean before the synchronising time), tested between wells with
  the KS test and Cliff's delta of the table explorer (`test_2samp_generic`, shown as its matrices are).

The band of synchronised signals is either the 95% interval of the mean over cells (the default, offered only
when the curve is a mean) or the spread across cells: the SD around a mean, the median absolute deviation around
a median.

No choice of unit in the GUI. Testing conditions is left to the
[cross-experiment module](Concept-Meta-analysis-across-experiments), with experiments as replicates.

## Rationale
The maintainer, on 2026-11-12: the Welch test on positions "was particularly slow, not sure it's a good idea,
tests on pooled cells seems enough", and the existing presentation of tests across conditions in the table
explorer should be reused; and "no need to include the restricted mean survival time, the log rank p value is
enough for survival".

Supporting reasoning (reconstructed, from the simulations of the concept page): with one well per condition,
neither cells nor positions separate a condition from its well (positions claimed an effect in 47% of null runs
once wells varied), so per-position tests buy little. The pooled-cell test answers "do these wells differ?"
exactly, which is what the window can answer. The slowness came from lifelines'
`restricted_mean_survival_time` (about 1.8 s per curve); the restricted mean is no longer computed.

## Alternatives
- Unit chosen by the user, positions by default (the concept's recommendation): more honest wording for designs
  with several wells per condition, rare in practice. Rejected, as was a band across positions for wells.
- Restricted mean survival time per well, to give the size and direction of a survival difference: built, then
  removed at the maintainer's request. Its variance from lifelines is that of one cell's restricted time, not of
  the estimate: whoever brings it back needs the Greenwood-type variance instead.
- A whole-curve permutation test for signals: finds when curves differ, slower and harder to explain. Not done.

## Consequences
Each result window states that it compares wells and that a condition needs repeated experiments. With many
cells, small differences between wells will come out significant. For signals Cliff's delta gives their size;
for survival only the curves do.
The signal tests reuse the one-sided KS convention of the table explorer. Both comparisons are computed in
`celldetective.comparisons`, without Qt, so they can be run from Python; the windows only display them.

Open: the KS p-values of the signals are not adjusted for the number of pairs, as in the table explorer,
while the log-rank p-values are Holm-adjusted. Whether to adjust them is left to the maintainer.

Sharing the explorer's tests changed them for the explorer too: `test_2samp_generic` computes Cliff's delta once
per pair with its own vectorised `cliffs_delta` (about 4 times faster; the `cliffs_delta` package is no longer
a dependency), labels a single grouping column by its value rather than a
one-element tuple, and orders groups as their values sort. The controls only the signal window uses (class of
cells, band, single-cell lines, scaling) moved to `SignalPlotWidget`, rather than being built in the shared base
and hidden in the survival window.
