| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-11-03 |
| Rationale source | Mixed |
| Code | `celldetective/utils/registration.py`, `estimate_drift` |

## Context
Registration can align each frame on the previous one or on the first. With `previous`, shifts accumulate with their errors ([PRE-3](Feature-Preprocessing)), so the question came up when assessing the feature.

## Decision
`previous` stays the default reference.

## Rationale
From the maintainer: "previous is fine". The maintainer gave no further reason. One supporting observation, not a stated reason: on the public `demo_adcc` movie, `first` jumped by hundreds of pixels (down to -739 px), as a field that changes over time stops resembling its first frame.

## Alternatives
`first`: 0.030 px RMS against 0.165 px with `previous` over 100 synthetic frames, but with the jumps above on real data. It remains available as an option.

## Consequences
Slow false drift remains possible on long movies, see [PRE-3](Feature-Preprocessing).

See [Preprocessing](Feature-Preprocessing).
