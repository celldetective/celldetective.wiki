| Field | Value |
|---|---|
| Type | Decision |
| Status | Proposed |
| Date | 2026-11-11 |
| Rationale source | Reconstructed |
| Code | `celldetective/utils/image_loaders.py` |

## Context
celldetective analyses 2D time-lapses. A movie with both Z and time was flattened into `T × Z` frames by `locate_stack`, while the loops counted `T` frames and read slices of the first time point (IMG-2 on [Image loading](Feature-Image-loading)). The docs say Z with time is unsupported, but the software accepted it.

## Decision
A movie with Z and time keeps its time points. Each time point is the maximum intensity projection of its slices, in every reader, with a warning naming the numbers of time points and slices. A movie with Z and no time takes Z as frames, as before.

## Rationale
Reconstructed: tracks and time values need the real time axis. A maximum projection is the usual 2D summary of a fluorescence stack, and it needs no parameter. A warning tells the user that what is analysed is not the raw slices.

## Alternatives
- **Refuse the file.** Safer, but it rejects data a projection handles in the common case.
- **Keep one slice, or let the user choose a projection.** Not built. A choice in the experiment settings would be the general version.

## Consequences
- Tracks have the right number of frames.
- The projection is wrong for brightfield or RICM stacks, where the brightest slice is not the in-focus one. Such movies should be projected before import.
- The eager reader holds every slice in memory before projecting (IMG-13 on [Image loading](Feature-Image-loading)).
