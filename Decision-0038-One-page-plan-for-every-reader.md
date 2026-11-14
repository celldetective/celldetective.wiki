| Field | Value |
|---|---|
| Type | Decision |
| Status | Proposed |
| Date | 2026-11-11 |
| Rationale source | Mixed |
| Code | `celldetective/utils/image_loaders.py` |

The removal of the frame-count fallbacks was approved by the maintainer ("if they're not needed anymore might as well"). The rest of the rationale is reconstructed from the limitations it closes, by the author of [PR #45](https://github.com/celldetective/celldetective/pull/45).

## Context
Four readers each worked out the layout of a TIFF on their own:
- `locate_stack` from the metadata axes;
- `locate_stack_lazy` from a memory map;
- `auto_load_number_of_frames` from three fallback strategies;
- `load_frames` from page numbers that assume time, then channel, in one file.

They disagreed on channel-first, Z-with-time, RGB, multi-file and NDTiff files (IMG-1 to IMG-9, IMG-15 on [Image loading](Feature-Image-loading)). Segmentation could then read other pixels than the viewer showed.

## Decision
Each file gets one page plan, built once per file version from tifffile's first series (`_get_page_plan`, `_build_page_plan`). The plan gives:
- the axes as celldetective reads them;
- the position of each `(T, Z, C)` plane;
- for a series that is not stored in file order, the file and page of each plane.

The frame count, the lazy reader and the loops read through it, and the eager reader takes its axes. The old frame-count fallbacks are removed. A file the plan cannot describe has no frame count.

## Rationale
Reconstructed: one description of the file removes the possibility that readers disagree, instead of fixing each reader for each layout. tifffile already parses ImageJ, OME, Bio-Formats multi-file sets, MMStack and NDTiff into a series, so following the series covers them without format-specific code. The exceptions are a retry without OME metadata when tifffile cannot parse it, and a page map for any series whose planes are not the file's pages in order.

## Alternatives
- **Fix each reader for each layout.** This was the old way: the rules for 5 channels and for Z lived in two places and diverged (Frame count row of the old Consistency table).
- **Make the eager reader read through the plan as well.** This would leave one path that reads pixels instead of three. Deferred in review as a larger rewrite, since the three agree on all tests and on 52 real files.

## Consequences
- The loops, napari, the Qt viewers and the frame count agree by construction. `TestReadersAgreeAfterFixes` checks the eager path against the others.
- Each `load_frames` call checks the file's modification time and size, so that a replaced file gets a new plan.
- A file tifffile cannot describe has no frame count (IMG-12 on [Image loading](Feature-Image-loading)). Resolved later without changing this decision: such a file has no plan, and both its frame count and its images fall back to its pages in order.
- The plan cache is capped at 64 files.
