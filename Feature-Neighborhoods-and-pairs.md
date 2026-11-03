| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released in `v1.6.5` as an older implementation. The code read here is only on `feat/contact-hazard-synthetic`; see [Neighborhood unification](Feature-Neighborhood-unification). |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/neighborhood.py`, `celldetective/relative_measurements.py`, `celldetective/gui/interactions_block.py`, `celldetective/gui/settings/_settings_neighborhood.py`, `celldetective/gui/viewers/contour_viewer.py` |

## Summary
Matches each cell of a reference population to neighbors at each frame, by distance between centres or by contact between masks, and writes counts into the tables. Pair measurements then give distance, velocity, angle and contact-site intensity for every pair that met. `ContactEdgeVisualizer` previews the mask-contact distance. The [Hazard model](Feature-Hazard-model), [Contact survival](Feature-Contact-survival) and [Attraction tests](Feature-Attraction-tests) build on this. [Neighborhood unification](Feature-Neighborhood-unification) covers the implementation change, and this page covers behaviour. The [neighborhood concept](https://celldetective.readthedocs.io/en/latest/concepts/neighborhood.html) is the user description.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | `distance_cut_neighborhood`, `mask_contact_neighborhood` and `measure_pairs` read in part. Missing: `process_neighborhood` runs pair measurement alone and pair event detection in the window's thread, position by position, without a progress window. |
| Library API | Done | `compute_neighborhood_at_position`, `compute_contact_neighborhood_at_position`, `measure_pairs`, `expand_pair_table`. |
| GUI | Partial | `NeighPanel`, `SettingsNeighborhood`, `ContactEdgeVisualizer`, with `tests/gui/test_settings_neighborhood.py` and `test_viewers.py`. Missing: `Test GUI` did not run at `59bc7c5`, and `contour_viewer.py` conflicts with `dev`. |
| Validation | Done | `test_interactions.py` (29) and `test_neighborhood_configurations.py` (18) check against the simulator's ground truth. CI at `59bc7c5` recorded no failure in the configuration tests on Full 3.11, per [Neighborhood unification](Feature-Neighborhood-unification). `test_interactions.py` results at that commit were not re-read. |
| Tests | Partial | Those files, plus `test_contact_site_intensity.py` (24). Not run locally. Missing: on this branch `tests/test_neighborhood.py` has only commented-out tests (`dev` has 37), and no test names `analyze_pair_signals`. |
| User docs | Done | `interactions.rst`, `concepts/neighborhood.rst` and two how-to pages. The mask-contact description matches the code; the rest was not audited. |
| Changelog | Done | `[Unreleased]` describes the mask contact and its viewer. Spot-checked. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Batch window | Process panel | Minor drift | Neighborhoods share one window, but pair measurement alone and pair event detection have none. |
| Units | Tracking | Minor drift | Distances are defined in pixels (`distance_cut_neighborhood`), while bTrack tables also give `POSITION_X_um`. |
| Storage | Other tables | Minor drift | Neighbor lists are stored in pickle files and counts in CSV. Deliberate: see [Decision 0004](Decision-0004-Pickled-neighbor-lists). |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| NEI-1 | Suspected: neighbors outside the field of view are invisible, with no correction for cells near the edge. | Cells near the frame edge can show fewer neighbors, which reads as less contact. | Exclude cells near the edges. | No edge correction seen in the part of `distance_cut_neighborhood` read | None |
| NEI-2 | A distance neighborhood uses centres, ignoring cell shape. | A large or elongated cell can touch a neighbor outside the circle, and the circle can include cells not in contact. | Use mask contact when masks are good. | `concepts/neighborhood.rst` | None |
| NEI-3 | Mask contact is computed on 2D masks. | Cells overlapping in projection count as in contact, and a poor mask creates or removes contacts. | Check with the contact viewer. | `mask_contact_neighborhood`; inference about 2D imaging | None |
| NEI-4 | A contact is proximity in an image, not proof of a functional interaction. | Counts and durations do not show that a synapse formed. | Add a functional readout. | Inference from the definition | None |
| NEI-5 | No pair event model ships. | Pair event detection is unusable until one is trained. | Train one. | `models/pair_signal_detection` | None |
| NEI-6 | Suspected: a column saved from the Table explorer does not reach the pair annotator. | The Table explorer writes only the CSV, while the pair annotator reads the pickle when one exists, so a new or edited column can look missing or old there. Not run. | Compute the neighborhood again after editing the table. | `save_as_csv_inplace_per_pos`; `pair_event_annotator.py`, table loading | None |

## Remaining work
1. Merge `dev`, reconciling its viewer changes with this branch's contact viewer.
2. Move pair measurement alone and pair event detection into the batch process.
3. Run the `dev` tests of `tests/test_neighborhood.py` against this code, as [Neighborhood unification](Feature-Neighborhood-unification) requires.

## Related
[Neighborhood unification](Feature-Neighborhood-unification), [Decision 0001](Decision-0001-One-neighborhood-implementation), [Hazard model](Feature-Hazard-model), [Contact survival](Feature-Contact-survival), [Attraction tests](Feature-Attraction-tests)
