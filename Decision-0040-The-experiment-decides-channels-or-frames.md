| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-10 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/utils/image_loaders.py` (`_effective_axes`, `_experiment_channel_count`) |

The maintainer chose this rule, labelled "Experiment decides", among the options offered when the demo stopped opening. The context below records what made the choice necessary.

## Context
A file with a channel axis but neither time nor Z is ambiguous. tifffile labels the frames of a plain 3D OME file as channels, and the demo movie `demo_ricm` (40 RICM frames, OME `CYX`) is such a file. The old rule took more than 5 channels for time (IMG-3), which broke a real 6-channel image. Fixing IMG-3 by always keeping channels made `demo_ricm` open as 1 frame of 40 channels.

## Decision
In a file with a `C` axis and neither `T` nor `Z`, the channels are read as frames when their number differs from the channel count of the experiment's `config.ini`, and kept as channels when it matches, however many there are. Both the `[Channels]` section and old-style configs count. Outside an experiment, or with no channel declared, the old rule (more than 5 means time) applies. Reading channels as frames is logged.

## Rationale
The experiment's configuration is what the user declared about the data, so it settles what the file's metadata leaves open. It fixes the 6-channel case and keeps `demo_ricm` working.

## Alternatives
Offered to the maintainer and not chosen: always keep channels (breaks `demo_ricm` and every tifffile 3D OME), and keep the >5 rule (IMG-3 stays). No others recorded.

## Consequences
- How a movie is read depends on `config.ini`, so the page plan is rebuilt when `config.ini` changes.
- A movie with as many frames as the experiment has channels, and no time axis, is read as one multi-channel frame.
- The rule only applies when the movie is at `<experiment>/<well>/<position>/movie/`.
