| Field | Value |
|---|---|
| Type | Decision |
| Status | Proposed |
| Date | 2026-10-15 |
| Rationale source | Reconstructed |
| Availability | Branch `feat/contact-hazard-synthetic` only, not on `main`, `dev` or in `v1.6.5` |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| Commit | `f2ab728` |
| Code | `celldetective/neighborhood.py`, `celldetective/processes/compute_neighborhood.py` |

The change is in the code. This page stays at `Proposed` only because the reason for
it is inferred: no commit states it, and a search of the GitHub PRs for "neighborhood"
found nothing. The maintainer can confirm or correct the Rationale section and then
set `Accepted`.

## Context
Before `f2ab728`, neighborhoods were computed by two sets of loops. `NeighborhoodProcess`,
which the GUI runs, had its own `distance_cut_neighborhood`, `mask_contact_neighborhood`,
`compute_neighborhood_at_position` and `compute_contact_neighborhood_at_position`
methods, alongside the functions of the same names in `celldetective/neighborhood.py`.
They shared some per-frame helpers, but not the loops.

The two had drifted apart (checked in the code before `f2ab728`, and in the commit bodies):

- The GUI process counted every cell as its own neighbor in a distance neighborhood
  within one population. The bug was found by the synthetic oracle tests added in
  `aa32c9c`, two days earlier.
- The GUI process did not measure contact-site intensity when computing a contact
  neighborhood, while the library could (`_measure_contact_intensity_at_t`). It only
  passed the channels on to the pair measurements.

## Decision
The library is the only neighborhood implementation. `NeighborhoodProcess` calls
`compute_neighborhood_at_position` and `compute_contact_neighborhood_at_position`, and
follows the frames through a `progress_callback`.

## Rationale
**On record (`f2ab728`):** the process "now calls it instead of keeping its own copy of
the loops". This says what changed, not why.

**Inference, not stated by anyone:**

- Two copies let results depend on whether an analysis ran from the GUI or from Python,
  and the two differences above show this had really happened.
- Each fix or speed-up had to be made twice. `aa32c9c` shows the cost: it fixed bugs
  with helpers shared between the two and added tests that compare them.
- With one copy, the simplification and speed work in the same commit reaches GUI users
  directly.

## Alternatives
None recorded. Keeping both copies with shared helpers and comparison tests was the
state left by `aa32c9c`, but nothing shows it was weighed as an alternative.

## Consequences
**Measured (`git show`):** `compute_neighborhood.py` went from 1014 to 211 lines and
`neighborhood.py` from 2426 to 1802. The commit body says "about 1750". The process is
263 lines at `59bc7c5`, which added batches.

**Easier:**

- A fix in `neighborhood.py` reaches both routes.
- `tests/test_neighborhood_configurations.py` still compares them
  (`test_gui_process_matches_the_library`), and now checks progress reporting and
  contact-site intensity through the process.

**Behaviour change:** contact neighborhoods computed from the GUI now write the
`contact_<channel>_mean`, `_max` and `_std` columns for the channels the GUI passes.

**Harder or left over:**

- The library's public functions now carry a GUI need, the `progress_callback` parameter.
- The process still has logic of its own: batches and the pair measurement step in
  `_run_protocol`, which rebuilds the neighborhood column name.
- This decision covers neighborhoods only. The other steps were not assessed, though
  `processes/track_cells.py` and `scripts/track_cells.py` still each resolve the
  population to its files.

**Not checked:**

- "Same outputs on 208 simulator cases" comes from the commit body. It compared old
  and new code, and "208" does not appear in the current test file, so the figure was
  not confirmed.
- Tests exist; they were not run for this page.
- A keyword search of `CHANGELOG.md` found no mention of this refactor or of the new
  GUI columns. This may need a docs pass.

## Related
[Neighborhood unification](Feature-Neighborhood-unification) rates the state of this work. [Concept-More-than-two-populations](Concept-More-than-two-populations): a similar split
between the GUI and library routes shows up there.
