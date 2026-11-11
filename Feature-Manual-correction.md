| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released in `v1.6.5`. The fixes below are on branch `fix/manual-correction` only (`f30ed8e1`, from `dev` at `ec03c21d`), not yet on `dev` or `main`. On `v1.6.5` the two bugs in Core behaviour are still present. |
| Verified at | `f30ed8e1` on `fix/manual-correction`, 2026-11-11 |
| Code | `celldetective/napari/utils.py`, `celldetective/napari/frame_segmentation.py`, `celldetective/napari/threshold_segmentation.py` |

## Summary
Three napari viewers for correcting results by hand. The segmentation viewer edits masks, saves them over the position's labels, and exports a frame or a crop as a training annotation. The track viewer reassigns track identities by double-click and rewrites the trajectory table. The annotation corrector (*Plugins > Correct a segmentation annotation*) edits an exported annotation in place. The segmentation viewer and the annotation corrector carry a side panel that segments the frame on screen with a model or a threshold configuration. User docs: [Correct a track](https://celldetective.readthedocs.io/en/latest/how-to-guides/basics/correct-a-track.html), [Annotate for segmentation](https://celldetective.readthedocs.io/en/latest/how-to-guides/basics/annotate-for-segmentation.html), and the *Mask visualization and correction* section of `segment.rst`.

How this was checked: all of `napari/utils.py` was read, along with the panels' write paths, the helpers they call (`auto_correct_masks`, `relabel_segmentation` in `utils/mask_cleaning.py`) and the GUI launchers (`process_block.py`, `InitWindow.correct_seg_annotation`). At `f30ed8e1`, the viewers were also driven offscreen on a synthetic position (napari 0.5.4): close prompts, the save warning, a double-click propagation and the track export. That script is not part of the repo. No viewer was opened by hand.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Done | Loading, editing and saving work in all three viewers. Bugs fixed in `f30ed8e1`: (1) `relabel_segmentation` drew the first untracked mask with the highest existing track ID, so a double-click on it moved that track's later masks; untracked masks now get IDs past every track in the table. (2) An annotation rectangle crossing the top or left edge gave an empty or wrong crop (`_roi_bounds` now clips it), and a `Shapes` layer mixing a polygon with rectangles made the export fail. (3) The double-click position was truncated rather than rounded, so about half the time it read the neighbouring pixel. |
| Library API | Partial | `control_segmentation_napari`, `control_tracks` and `correct_annotation` each open a napari session. Usable without a viewer: `propagate_identity`, `prepare_track_export`, `merge_labels`, `combine_labels`, `threshold_frame`, `auto_correct_masks`, `relabel_segmentation`. |
| GUI | Partial | Reached from the eye buttons of SEGMENT and TRACK and from *Plugins > Correct a segmentation annotation*. Loading errors and annotation-open errors are shown in a message box, and the three viewers ask before closing with unsaved edits (`guard_unsaved_close`). Missing: a failure inside the save or export buttons still goes only to the log, or is raised through magicgui. |
| Validation | N/A | The edits are made by the user, and the feature produces no estimate. |
| Tests | Partial | New files: `tests/gui/test_manual_correction.py` (36) covers propagation, the export, crop bounds, the save warning and the close guard; `tests/test_mask_cleaning.py` (14) covers `auto_correct_masks` and `relabel_segmentation`. The existing panel files pass too: frame segmentation (41), threshold (38), annotation (11), layer controls (4). All were run locally at `f30ed8e1` in the `celldetective` env; the three bug tests fail on `dev`. Missing: the `export_labels` and `export_annotation` closures, and the double-click handler itself, are exercised only by the offscreen script outside the repo. |
| User docs | Done | `correct-a-track.rst` explains what a double-click does, the two-click swap fix, label 0, the split, and the stale event columns (COR-4, COR-6). `segment.rst` warns that saving labels makes tables stale (COR-2). Defaults in `annotate-for-segmentation.rst` match the code. |
| Changelog | Done | `[Unreleased]` on `fix/manual-correction` lists the fixes and the new prompts. Checked against the code. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Undo | The panels in the same viewer | Minor drift | Model and threshold runs push one undo step (`record_undo`). Track propagation does not; the double-click question now says what will happen instead. |
| Regions of interest | Threshold panel and annotation export | Minor drift | The threshold panel accepts any closed shape in any shapes layer and reuses regions from earlier frames. The annotation export reads only 4-vertex shapes on the current frame in the layer named `Shapes`. |
| Unsaved changes | Event and phenotype annotators | Minor drift | The three correction viewers now ask before discarding edits. The annotators still do not. |
| Errors and logging | The rest of the GUI | Minor drift | Loading and open errors go to a message box. A failure inside the save or export buttons goes to the log. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| COR-1 | Tied to `napari<0.6.0`. The layer controls and the undo step both go through private napari API. | A napari upgrade may need porting work. On a napari that has moved `_save_history`, a segmentation run from the panel silently gets no undo step. | Keep the pin. | `requirements.txt`; `_layer_controls` in `napari/utils.py`; `record_undo` in `frame_segmentation.py` | None |
| COR-2 | *Save the modified labels* rewrites every frame of the position, not only the edited ones, and renumbers each frame from 1. This also gives some unedited cells (concave, or lying diagonally) a new ID. The tables find masks by `class_id`. Since `f30ed8e1` the viewer warns before saving over a tracked position, but saving still invalidates the tables. | After a save, tracks, measurements and contacts refer to other cells until tracking and the steps after it are re-run. | Correct the segmentation before tracking. After any save, re-run tracking and everything downstream. | `export_labels`; `auto_correct_masks`; `test_an_unedited_diagonal_cell_changes_label` | None |
| COR-3 | Masks cannot be edited in the track viewer: paint, erase, fill and polygon are locked. | A segmentation error found while checking tracks must be fixed in the segmentation viewer, and the re-tracking this then needs (COR-2) replaces any track corrections already exported. | Finish segmentation corrections before correcting tracks. | `lock_controls` in `launch_napari_viewer` | None |
| COR-4 | A track correction changes `TRACK_ID` only. Event columns (`class_*`, `t_*`, `status_*`), neighborhood columns and pair tables keep the identities they were computed with. Since `f30ed8e1` the export lists the stale event columns. | A track built from two cells carries one cell's event time on some rows and the other's on the rest, until event detection is run again. | Re-run event detection and neighborhoods after correcting tracks. | `prepare_track_export`; `_event_columns` | None |
| COR-5 | A cell added to a track by double-click gets only a position, a frame, `class_id` and `TRACK_ID`. The export says how many were added, but the count is kept as a running total, so a cell added and then removed is still counted. | Its measurement columns are empty (NaN) until the measurements are run again. | Re-run the measurements. | `_detection_rows`; `shared_data["added"]` | None |
| COR-6 | A double-click acts from the clicked frame to the end of the movie and cannot be undone. Fixing a swap between two cells takes two double-clicks. With label 0 it removes the cell from that frame on; on the cell's own track it splits the track. The question now says which of these will happen. | A misclick changes identities in every later frame, and the only way back is to close the viewer without exporting. | Export often, and keep a copy of the trajectory table. | `propagate_identity`; `propagation_question` | None |
| COR-7 | Closing asks when edits are unsaved, but: exporting an annotation clears the flag for every frame, not only the one exported; with napari's own close confirmation on, the user gets two dialogs; and a programmatic `viewer.close()` declined at the prompt leaves a half-closed window. The viewers do not block the main window, so the same position can be open twice or reprocessed while open, and the last save wins. | Edits on frames other than the exported annotation can be lost without a prompt. Corrections can be overwritten by another viewer or a pipeline run. | Save before closing, and keep one viewer per position. | `guard_unsaved_close`; `clear_unsaved` in `export_annotation`; `viewer.show(block=False)` in `process_block.py` | None |
| COR-8 | The annotation export crops only to 4-vertex shapes drawn on the current frame in a layer named `Shapes`. A rotated rectangle is exported as its bounding box. Other shapes layers, including the threshold panel's `ROIs`, are ignored. | With no such shape on the frame, the whole field is exported where a crop was meant. | Use napari's *New shapes layer* and plain rectangles, drawn on the frame being exported. | `export_annotation`; `_roi_bounds` | None |
| COR-9 | In add mode (*Replace* unticked), the panels only fill background, so a new object that overlaps an existing mask is cut down to the part that does not overlap. A threshold region takes or leaves an object by its centroid. | Leftover fragments can enter the saved labels, and a curved cell can be dropped from a region it mostly lies in. | Use *Replace*, or erase before re-segmenting. | `merge_labels`; `_labels_in_region` | None |

## Remaining work
1. Merge `fix/manual-correction` into `dev` through a pull request.
2. Save only the frames that were edited (`paint` and `record_undo` know the frame), so that unedited frames keep their IDs. This is the root fix for COR-2; the warning is a stopgap.
3. Record track propagation in an undo history (COR-6).
4. Track the unsaved flag per frame, so that an annotation export clears only its own frame (COR-7).
5. Test `export_labels` and `export_annotation` in the repo, not only offscreen.
6. Remove the unused copy of `relabel_segmentation`, `view_tracks_in_napari` and `control_tracks` in `utils/experiment.py`, which still has the untracked-ID bug.
7. Let the annotation export read the same regions as the threshold panel (COR-8).

## Related
[Segmentation](Feature-Segmentation), [Tracking](Feature-Tracking), [Model training](Feature-Model-training), [Annotators and viewers](Feature-Annotators-and-viewers), [Event detection](Feature-Event-detection)
