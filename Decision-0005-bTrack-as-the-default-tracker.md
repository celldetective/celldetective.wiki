| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2023-07-13 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/tracking.py`, `celldetective/gui/settings/_settings_tracking.py` |

The date is the earliest commit found using bTrack (`7198c9cc`).

## Context
The first tracking code used bTrack. trackpy was added on 2024-12-03 as a second option (`e7ca77ce`).

## Decision
bTrack is the default: selected in the settings window, used when no tracking instructions exist, and the default of `track(btrack_option=True)`.

## Rationale
From the maintainer: it came first. The default records the order of development, not a comparison of the two trackers.

The docs recommend bTrack for crowded scenes and division (`track.rst`, `configure-and-run-tracking.rst`). That is a separate claim, and no comparison backing it was found in the repository.

## Alternatives
None recorded at the time. Changing the default is now being explored in [Default tracker](Concept-Default-tracker).

## Consequences
- New users meet the tracker with the larger configuration, a JSON motion model, unless they switch.
- The tutorial `first-experiment.rst` already tells users to select trackpy, so the first thing a newcomer does is change the default.

See [Tracking](Feature-Tracking).
