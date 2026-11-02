| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Not assessed |
| Availability | Branch `feat/contact-hazard-synthetic` only. The notebook also has uncommitted changes that need uncommitted library code. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| Code | `celldetective/utils/synthetic_interactions.py` |

## Summary
Simulates effector-target movies with a known ground truth (`simulate_interactions`, `write_experiment`), including killing mechanisms. The demo notebook `demos/synthetic_parameter_recovery.ipynb` recovers the simulated parameters. The tests of the neighborhood, hazard and attraction work use it as their oracle, so it cannot be left out of the release while they are in.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | `simulate_interactions` exposes the options the CHANGELOG lists. Missing: each mechanism was not re-derived, and the notebook parts that exercise them did not run in CI. |
| Library API | Done | Importable; public functions have docstrings, apart from the command-line `main`. |
| GUI | N/A | A developer and test tool with no window; run from Python or `main`. |
| Validation | Done | `tests/test_synthetic_interactions.py` checks the movie against its recorded ground truth, with no failure in CI at `59bc7c5` on Full 3.11 (Linux and Windows). |
| Tests | Partial | 25 tests exist, and the notebook part I is collected in CI. Missing: the later parts are behind `CELLDETECTIVE_FULL_NOTEBOOKS` (about 12 minutes) and were skipped in CI. Not run locally. |
| User docs | Partial | Mentioned in the hazard guide. Missing: `celldetective.utils.synthetic_interactions` is not in `docs/source/API.rst`. |
| Changelog | Done | `[Unreleased]` entries for random deaths, killing mechanisms, `write_experiment`, the notebook and blind effectors. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Sibling comparison | None | Not assessed | The module has no sibling doing a similar job. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| SYN-1 | Suspected: simulated cells are idealised, so recovering a parameter here does not show the analysis works on real movies. | A green synthetic check can be read as more than it shows. | Treat it as a necessary check, and validate on real data too. | Inferred from the `simulate_interactions` parameters (radii, speed, contact durations) | None |

## Remaining work
1. Commit the notebook so that it matches the committed library code.
2. Run the later notebook parts once before the release.
3. Add the module to `docs/source/API.rst`, or decide it stays internal.

## Related
[Release 1.7.0](Release-1-7-0), [Hazard model](Feature-Hazard-model), [Attraction tests](Feature-Attraction-tests), [Neighborhood unification](Feature-Neighborhood-unification)
