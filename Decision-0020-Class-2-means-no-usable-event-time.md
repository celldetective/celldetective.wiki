| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-07 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/measure.py` (`estimate_time`, `classify_irreversible_events`, `classify_unique_states`), `celldetective/utils/signal_windowing.py` (`ELSE`), `celldetective/utils/event_status.py` (`event_status`), `celldetective/gui/interactive_timeseries_viewer.py` |

> **Amended on 2026-11-08** by [Decision-0028](Decision-0028-Class-2-has-no-event-time): a class 2 cell no longer gets the first observed frame as time. It has time -1 and status NaN. The meaning of class 2 is unchanged.

## Context
On `dev` (`e5ce790`), class 2 has three meanings on the condition route: the event had already happened, the time fit failed (`estimate_time`), and "positive most of the time" (`classify_unique_states`). Since `e5ce790`, `event_status` gives class 2 a status of 1 at every frame, so a cell whose fit failed reads as already past the event.

The Zenodo record describes class 2 as "the event already occurred prior to observation" (`links/zenodo.json`). The maintainer states that the signal datasets also put noisy or unusable tracks in class 2. The annotator that produced them labels the button "Left-censored/Else" (`interactive_timeseries_viewer.py`), and `ELSE = 2` in `signal_windowing.py` reads "left-censored / miscellaneous". The models trained on them can therefore predict class 2 for a noisy track.

## Decision
Class 2 means "no usable event time": the event happened before the cell was first observed, or the track cannot be used. This is the meaning the datasets, the models and the annotator already use, and the condition route keeps it. No class 3 is added. 42 stays "deleted".

The status of a class 2 cell follows its time:
- Time -1 (models, annotator, failed fit, median check): status NaN at every frame, because the cell may not be past the event.
- Time set to the first observed frame, when the condition route sees the cell positive there ([Decision-0023](Decision-0023-Transition-at-first-observed-frame-is-class-2)): status 0 before it, 1 from it on.

## Rationale
The maintainer did not want to make the Zenodo datasets and models obsolete. Those mix "before observation" with noisy tracks, so a narrower class 2 would have given it a different meaning depending on whether it came from a model or a condition. Status 1 throughout would show a noisy track as already past the event, which is wrong for any cell in class 2 for being unusable.

## Alternatives
- Class 2 only for "before observation", new class 3 "ambiguous" for unresolved cells on the condition route: first chosen, then dropped once the maintainer stated that the datasets also use class 2 for noisy tracks. Models would still give class 2 both meanings.
- Retrain on relabelled datasets with a separate class for noisy tracks: not chosen, no retraining planned.
- Keep status 1 throughout for class 2 (as since `e5ce790`): not chosen, see Rationale.
- Leave the code as it is and document the three meanings: not chosen.

## Consequences
- `event_status` must give NaN to class 2 with time -1, and the 0-then-1 step to class 2 with a time set.
- Status plots and anything that averages status must tolerate NaN. A real left-censored cell from a model no longer counts as "positive" in those plots.
- Survival already leaves class 2 out. It should log how many cells it leaves out.
- The failed fit and the median check need no new class, but stay distinguishable from a left-censored cell only by their time (-1) and status (NaN), not by their class.
- Tables classified before the change keep their status for class 2 cells, as with [ANN-1](Feature-Annotators-and-viewers).

See [Concept-Event-classes-and-status](Concept-Event-classes-and-status) and [Event detection](Feature-Event-detection).
