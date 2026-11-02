| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | `shift_tracks`, `arrival_test`, `approach_bias` committed on `feat/contact-hazard-synthetic` only. The other tests, `per_condition` and the whole spatial relations window are uncommitted. |
| Verified at | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| Code | `celldetective/attraction.py`, `celldetective/gui/spatial_ui.py` |

## Summary
Tests whether one population is drawn to another or only meets it by chance, against the same tracks shifted around the field. The working tree adds G(r), g(r), a population distance, and a "spatial relations" window under "Positions" in the Analysis tab. `celldetective/gui/spatial_ui.py`, its test and its how-to guide are untracked files.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | `arrival_test`, `approach_bias`, `nearest_target_distances`, `pair_correlation`, `population_distance`, `per_condition` all present, no stubs. Their statistics were not audited. Missing: only three functions are committed. |
| Library API | Done | Every public function has a docstring (checked with `ast`); `celldetective.attraction` is listed in `docs/source/API.rst`. |
| GUI | Partial | `ConfigSpatial` is wired from `analyze_block.py` `configure_spatial`, and errors go through `generic_message`. Missing: uncommitted, on the UI thread with no progress even though each test repeats over `n_shifts`. |
| Validation | Partial | `tests/test_attraction.py` tells blind, attracted and late-recruited synthetic effectors apart. Missing: no real data. |
| Tests | Partial | Tests exist: 17 library (11 committed) and 10 GUI (untracked). On a copy of the working tree the library tests passed. Three GUI viewer tests failed with `ZeroDivisionError` in superqt 0.7.7 `SliderLabel.setValue` (`test_viewer_moves_through_the_frames`, `test_viewer_keeps_only_what_it_draws`, `test_viewer_trails_follow_each_track_in_time`), with PyQt5 offscreen. It may come from the offscreen platform's font metrics; not established. The committed library tests had no failure in CI on Full 3.11 at `59bc7c5`; the rest have never run in CI. |
| User docs | Done | `docs/source/how-to-guides/advanced/test-attraction-or-chance.rst` (untracked). Spot-checked only. |
| Changelog | Done | `[Unreleased]` covers the library and the window; the window entry is in the uncommitted part of the file. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Generality | Neighborhoods | Consistent | The window takes any two populations with `POSITION_X`, `POSITION_Y`, `FRAME` tables. |
| Naming | Hazard model | Minor drift | The window says reference and moving; library arguments are `targets` and `effectors`. |
| Long computation feedback | Neighborhoods | Minor drift | Wait cursor, no progress window. |
| Errors and logging | Hazard model | Consistent | Same pattern; no `print`. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| ATT-1 | Contact is the distance between cell centres, and it must be set by the user. | Set below the true docking range, blind effectors look attracted. | Use the sum of the two radii, which the window proposes from median areas. | `test_contact_distance_below_capture_range_inflates_blind_arrivals` | None |
| ATT-2 | G(r), g(r) and the population distance count effectors already sitting on targets. | Long retention raises them as attraction does, so they alone cannot show attraction. | Read them with `arrival_test`, which scores free steps only. | Module docstring of `attraction.py` | None |
| ATT-3 | Positions, not cells, are the independent replicates. | A condition imaged in a single position gives no replicate to compare between conditions. | Select several positions per condition. | Module docstring; `test-attraction-or-chance.rst` | None |
| ATT-4 | Needs tracked effectors (`TRACK_ID`). | Untracked populations cannot be scored as the moving population. | Track first. | `_Field`, `shift_tracks` | None |
| ATT-5 | Suspected: the wrap-around shift assumes the field has no fixed structure of its own. | Effectors kept out of part of the field, or crowded at an edge, may give a misleading null band. | None known | Inferred from `shift_tracks`; not tested | None |
| ATT-6 | If the image shape cannot be read, the field size falls back to the extent of the cells. | A shifted-track null on a slightly wrong field, signalled only by a log warning. | Pass `shape` in the API. | `_field_shape`; `ConfigSpatial.__init__` catches the failure | None |

## Remaining work
1. Commit and push the uncommitted functions, the window, its tests and its guide.
2. Get them through CI, including `Test GUI`.
3. Try the window on one real experiment with a known answer.
4. Test ATT-5 on a simulated field with an excluded region.

## Related
[Release 1.7.0](Release-1-7-0), [Synthetic experiments](Feature-Synthetic-experiments)
