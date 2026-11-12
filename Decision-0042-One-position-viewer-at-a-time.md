| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-12 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/napari/open_viewers.py` (`register_viewer`, `refuse_if_viewer_open`), `celldetective/napari/utils.py` (`launch_segmentation_viewer`, `launch_napari_viewer`), `celldetective/gui/process_block.py` (`check_segmentation`, `open_napari_tracking`) |

## Context
The segmentation and track viewers open without blocking the main window, so a second viewer could be opened on a position that was already open. Each viewer saves what it holds, and the last save wins, so one viewer's corrections could be written over by the other's ([COR-7](Feature-Manual-correction)).

## Decision
Only one napari viewer can be open on the positions at a time. Asking for a second one, on the same position or on another one, shows a message box and brings the open viewer to the front. The annotation corrector (*Plugins > Correct a segmentation annotation*) works on a file outside the positions and is exempt.

## Rationale
The maintainer, on 2026-11-12: a second viewer on a position already open "can be in conflict", and "in general don't allow two instances of napari at the same time except for annotation correction plugin".

## Alternatives
- One viewer per position, with viewers on different positions allowed side by side: the first half of the option written under COR-7. The maintainer asked for the broader rule.
- Warn when a position open in a viewer is reprocessed: the other half of that option. Not done, and not ruled out (see Consequences).

## Consequences
The check runs when the eye button is clicked, before anything is loaded, and again just before napari opens, because two loads started one after the other both reach that point. Closing the viewer lets the next one open. Comparing two positions side by side in napari is no longer possible from the GUI. The rule does not cover a pipeline run on a position that is open in a viewer, nor the preview viewers opened from scripts (`_view_on_napari`).
