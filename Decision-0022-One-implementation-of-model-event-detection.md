| Field | Value |
|---|---|
| Type | Decision |
| Status | Proposed |
| Date | 2026-11-07 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/signals.py` (`analyze_signals`), `celldetective/processes/detect_events.py` (`SignalAnalysisProcess.process_position`) |

## Context
`process_position` is a copy of `analyze_signals`, "adapted ... to include progress". On `dev` (`e5ce790`) the two have drifted:
- The process reads the label with `config.get("label")`, the library with `_extract_config_label`.
- Only the library adds the `"None"` column for a model with an empty channel, so the process would fail on such a model.
- They map predictions back to tracks differently. The library assigns by group order over the uncleaned table, which holds only while `clean_trajectories` keeps every track in the same order. The process maps by track ID, and gives a track that cleaning dropped class 0 at time 0: a false event at the first frame.

## Decision
One core function selects the channels, builds the signals, predicts and writes the columns, and maps results by track ID. It takes an optional progress callback. `analyze_signals` and the process both call it.

## Rationale
The maintainer chose this option. Fixes no longer have to be made twice: `e5ce790` changed both files.

## Alternatives
- Keep two copies, fix the drift and test that they give the same output: not chosen.
- Leave it: not chosen.

## Consequences
- A dropped track gets no class rather than a false event.
- [Pair event detection](Feature-Neighborhoods-and-pairs) moving to a process can follow the same pattern.

See [Event detection](Feature-Event-detection).
