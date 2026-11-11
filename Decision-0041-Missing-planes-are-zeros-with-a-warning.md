| Field | Value |
|---|---|
| Type | Decision |
| Status | Proposed |
| Date | 2026-11-11 |
| Rationale source | Reconstructed |
| Code | `celldetective/utils/image_loaders.py` (`_build_page_plan`, `_read_images`) |

## Context
A series can name planes that no file holds. Examples are a multi-file OME-TIFF set copied without all its files, a Micro-Manager acquisition stopped early, and Magellan tiles that were never imaged. tifffile fills these planes with zeros, and celldetective muted its warning. The loops did not read the other files at all (IMG-9 on [Image loading](Feature-Image-loading)).

## Decision
Missing planes are read as zeros in every reader. When the page plan is built, one warning gives how many planes are missing, and why they may be (files that could not be read for OME, an acquisition stopped early or tiles not imaged otherwise).

## Rationale
Reconstructed: zeros keep the frame numbering and the movie length, so the planes that exist stay usable and the readers agree with tifffile. A single warning per file version makes the gap visible without repeating it on every frame.

## Alternatives
- **Refuse the movie.** This would lose an aborted acquisition whose acquired part is valid.
- **Drop the missing frames.** This shifts the time of every later frame and breaks the channel interleaving.

## Consequences
- Segmentation runs on black frames where planes are missing, giving no cells there, rather than stopping.
- The tifffile warning stays muted, and celldetective's warning replaces it.
