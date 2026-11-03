| Field | Value |
|---|---|
| Type | Concept |
| Status | Exploring |
| Updated | 2026-11-03 |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |

The maintainer has said trackpy could become the default in the next release, 1.7.0, because it is much easier to use. **Which option to take is not decided.** The options below are input for that decision. No tracker was run for this page, and the two were not compared.

## Problem
bTrack is the default only because [it came first](Decision-0005-bTrack-as-the-default-tracker). It is configured through a JSON motion model, whereas trackpy asks for two values: a search range and a memory (`_settings_tracking.py`). A biologist who cannot judge a motion model gets the harder tracker by default, and the tutorial `first-experiment.rst` already tells them to switch to trackpy.

## Constraints
- Biologists work in the GUI, and may not notice that a default changed.
- Experiments already analysed must keep their tracker. Saved instructions hold `btrack_option`, and older ones without the key read as bTrack (`track_cells.py`).
- Tracks feed event times, contacts and survival, so a tracker change can alter results without an error.

## What differs today
| Aspect | bTrack | trackpy | Evidence |
|---|---|---|---|
| Settings | JSON motion model, optional features | Search range in px (window default 30), memory in frames (default 0) | `generate_config_trackpy_panel_contents` |
| Cell features in linking | Yes | No | `track` clears them when it extracts objects itself; `tp.link` receives only positions and frames in use |
| Lineage columns | From the tracker | Constants | `_run_trackpy_tracking` |
| `POSITION_X_um`, `POSITION_Y_um` | Written | Not written ([TRK-5](Feature-Tracking)) | `track` writes them only in the bTrack branch |
| Too many candidates in a crowd | Not assessed | `SubnetOversizeException` skips the position, with a log message | `TrackingProcess.process_position` |
| Tests that run the tracker | Not assessed | One found, `test_tracking_image_shape.py` | `grep` over `tests/` |

With memory at 0, a cell missed for one frame would become two tracks. That is an inference from what memory means, not a measurement. It would matter for events and survival, because short broken tracks change who is observed for how long.

## Options
### Option A: trackpy as the default in the settings window only
Change the checked radio button in `_settings_tracking.py`, and update `tests/gui/test_settings_tracking.py`, `track.rst` and `configure-and-run-tracking.rst`. Saved instructions, `track()` and the no-instructions fallback stay on bTrack. Small cost. The risk is that the GUI and Python defaults differ, and that a run without opened settings still uses bTrack.

### Option B: trackpy as the default everywhere
Option A, plus `track(btrack_option=False)`, and fallbacks in `track_cells.py` and `scripts/track_cells.py`. These need default values for search range and memory, because trackpy refuses `None`. Changing the library default breaks callers relying on it, which needs a CHANGELOG entry and a SemVer judgement.

### Option C: keep bTrack, and make it easier
Keep the default and offer presets from the shipped `tracking_configs`. No change to results, but it doesn't remove the difficulty the maintainer describes.

### Option D: ask when tracking is first configured
No default: the window asks about crowding and division and suggests a tracker. More GUI work, and the advice would need the comparison below to back it.

## Recommendation
Recommendation only: **Option A, after three preconditions.**
1. Write the calibrated columns for trackpy ([TRK-5](Feature-Tracking)), since the default should not produce a poorer table.
2. Compare both trackers on the [simulator](Feature-Synthetic-experiments), which records true identities, in sparse and crowded movies. The results also tell the docs what to recommend.
3. Choose defaults from that comparison. A search range of 30 px does not depend on the calibration, so consider deriving it from pixel size and a speed in µm/min.

Option A matches the reason given, ease in the GUI, without breaking Python users. The maintainer targets [Release 1.7.0](Release-1-7-0), so the preconditions fall in that release too.

## Open questions
- Should the library default change too, or stay? Maintainer. Scripting use is expected to continue ([Decision 0007](Decision-0007-Processes-for-the-GUI)), which favours keeping it.
- How do the trackers compare on crowded killing assays? The simulator can answer in part, and real movies are also needed.
- Does anything need the lineage columns? Maintainer. See [TRK-1](Feature-Tracking).

## Related
[Decision 0005](Decision-0005-bTrack-as-the-default-tracker), [Tracking](Feature-Tracking), [Synthetic experiments](Feature-Synthetic-experiments), [Release 1.7.0](Release-1-7-0)
