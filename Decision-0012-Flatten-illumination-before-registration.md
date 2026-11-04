| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-03 |
| Rationale source | Mixed |
| Code | `celldetective/utils/registration.py`, `celldetective/preprocessing.py`, `celldetective/gui/layouts/registration_layout.py` |

## Context
Uneven illumination is fixed to the camera, so it competes with the sample in the correlation and pulls the estimated drift towards zero ([PRE-8](Feature-Preprocessing)). The question from the maintainer was whether flattening really works better, and if so, why it would not be the default.

## Decision
Registration subtracts a real-space Gaussian of sigma 20 px from each frame before the correlation, by default (`highpass_sigma=20.0`, the "Flatten" field in the GUI). Setting it to 0 turns it off. The registered stack itself is not flattened: only the shifts change.

## Rationale
The default follows from the maintainer's question above. The numbers below are from one-off runs, not kept in the repo.

- Synthetic movies, 80 conditions, `previous` reference: drift recovered within 1 px in 31 conditions against 17 without flattening, within 3 px in 56 against 29, median RMS error 2.44 px against 7.62 px. Flattening was better by more than 1 px in 44 conditions and worse by more than 1 px in 5.
- Public demo movie (`demo_adcc`, 44 frames, 4 channels, 2048 px), with imposed drift and added illumination, 20 conditions: mostly much better, for example channel 0 from 13.48 to 0.87 px and channel 3 from 13.82 to 1.38 px. With no added illumination the difference is negligible.

## Alternatives
- Fourier high-pass: far worse, 19 of 80 synthetic conditions within 1 px against 31.
- Phase normalization: much worse on the demo movie.
- Keeping flattening off by default: rejected for the results above.

## Consequences
- It can fail badly where it did not before: on the demo movie, channel 2 at a tenth of its signal with strong illumination went from 13.75 to 247.69 px ([PRE-15](Feature-Preprocessing)). The 5 worse synthetic conditions all had very low signal and coarse structures.
- It does not help with a static camera pattern ([PRE-14](Feature-Preprocessing)), or with fluorescence channels of moving cells ([PRE-13](Feature-Preprocessing)).
- The Gaussian costs 0.75 to 0.83 s per 2048 px frame against about 0.2 s for the FFT. Downscaling reduces it.

See [Preprocessing](Feature-Preprocessing).
