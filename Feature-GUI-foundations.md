| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released. Since `v1.6.5`, `control_panel_block.py` and `components.py` changed on this branch, and `figure_canvas.py` and `gui_utils.py` have uncommitted changes. |
| Verified at | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/gui/base/components.py`, `celldetective/gui/base/app_style.py`, `celldetective/gui/base/styles.py`, `celldetective/gui/base/threads.py`, `celldetective/gui/base/help_panel.py`, `celldetective/gui/base/collapsible.py`, `celldetective/gui/gui_utils.py` |

## Summary
The shared layer under every window: base window classes, the application style, tool buttons and checkable combo boxes, collapsible blocks, helpers that ask yes or no questions, and a safe way to run and stop background threads. Biologists see it as a uniform look and helpers that point to the tutorials. Developers get crash-safe thread teardown.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Done | `CelldetectiveWidget`, `CelldetectiveMainWindow`, `CelldetectiveDialog`, `CelldetectiveStyle` (installed in `__main__.py`), `HelpPanel` over the JSON trees of `gui/help`, `start_tracked` and `stop_thread`. All 11 trees parse, checked with a script. |
| Library API | N/A | Qt widgets, not an analysis interface. |
| GUI | Done | 40 modules use the base classes (`grep`). Helpers are wired in the process, preprocessing and interactions blocks, among others. |
| Validation | N/A | No scientific output. |
| Tests | Partial | `test_app_style.py`, `test_base_components.py`, `test_collapsible.py`, `test_sliders.py`, `test_table_view.py`, `test_plot_selector.py` and `test_thread_lifetime.py` exist. CI run 39024595709 at `e5ce790` on `dev`: all 16 jobs success. At `59bc7c5`, `Test GUI` did not run. Not run locally. Missing: `grep` finds no test of `HelpPanel` or the trees, so a broken tutorial link goes unnoticed. |
| User docs | N/A | Internal layer; user windows are documented per step. |
| Changelog | Done | The `1.6.x` entries on the new visual style and on threads kept alive at teardown match `app_style.py` and `threads.py`. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Window base classes | `CelldetectiveDialog` | Minor drift | `DynamicProgressDialog` and `InteractiveEventViewer` use `QDialog, Styles`, and `CelldetectiveProgressDialog` has no styled mixin, so they miss the combo box and button focus styling. The napari panels are `QWidget` docked in napari, where this is expected. |
| Thread lifetime | `start_tracked`, `stop_thread` | Minor drift | Eleven modules use them. `_SegmentationWorker` and `_ThresholdWorker` in `napari/` are started with a bare `worker.start()`, and are not protected in the way `threads.py` describes. |
| Shared helpers | `gui_utils.py` | Minor drift | Holds unrelated widgets, including `PreprocessingLayout` and `PreprocessingLayout2`, and `from celldetective.filters import *`. Colors are declared in both `styles.py` and `app_style.py`. |
| Help content | Tree files | Minor drift | `grep` finds no reference to `cell-populations.json`, so that helper is never shown. Its text says interactions between more than two populations are unsupported. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| GUI-1 | A thread that does not stop within the timeout (5 s by default) keeps running after its window closes. This is deliberate: `terminate()` would risk a crash. | Work can continue unseen in the background, with only a log warning. | Wait for the end of the operation before closing. | `stop_thread` | None |
| GUI-2 | Helper advice is written by hand in JSON, separately from the code it describes. | Advice and links can go out of date. `1.6.x` fixed tutorial links to pages that do not exist. | Check against the docs. | `gui/help`, `CHANGELOG.md` | None |

## Remaining work
1. Add a test that loads each tree and checks that its links exist in `docs/source`.
2. Start the napari workers through `start_tracked` and stop them with `stop_thread`.
3. Move `DynamicProgressDialog` and `InteractiveEventViewer` to `CelldetectiveDialog`.
4. Wire or delete `cell-populations.json`, once [More than two populations](Concept-More-than-two-populations) settles.
5. Split `gui_utils.py` and merge the two preprocessing layouts, if they are not needed separately.

## Related
[Decision 0007](Decision-0007-Processes-for-the-GUI), [Decision 0008](Decision-0008-One-process-per-GUI-test-file), [Batch processing](Feature-Batch-processing), [Annotators and viewers](Feature-Annotators-and-viewers), [Test suite and CI](Feature-Test-suite-and-CI)
