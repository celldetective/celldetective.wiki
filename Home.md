Welcome to the celldetective wiki!

This is the project's engineering record: why it is built this way, how finished each development is, what it does not handle, and what the next release commits to. User documentation is on [readthedocs](https://celldetective.readthedocs.io).

<!-- wiki:generated:start -->
## Releases

| Release | Status | Goal |
|---|---|---|
| [1.7.0](Release-1-7-0) | Planning | Proposed: bring the contact analysis work (hazard model, contact survival, attraction tests) to biologists, on one neighborhood implementation, together with the annotator refactor and fixes waiting on `dev`. |

## Features

| Feature | Status | Consistency | Availability | Verified at |
|---|---|---|---|---|
| [Annotators and viewers](Feature-Annotators-and-viewers) | Partial | Consistent | On `dev` (PR #41, `1d98402`), not on `main`. The branch `feat/contact-hazard-synthetic` holds an older pre-review copy that conflicts with it. | `e5ce790` on `dev`, 2026-11-02 |
| [Attraction tests](Feature-Attraction-tests) | Partial | Minor drift | `shift_tracks`, `arrival_test`, `approach_bias` committed on `feat/contact-hazard-synthetic` only. The other tests, `per_condition` and the whole spatial relations window are uncommitted. | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| [Contact survival](Feature-Contact-survival) | Partial | Minor drift | Uncommitted working tree only: on no branch and not pushed. | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| [Hazard model](Feature-Hazard-model) | Partial | Divergent | Branch `feat/contact-hazard-synthetic` only: not on `main` or `dev`, in no tag. Lag scan, delay range and event rates are uncommitted | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| [Neighborhood unification](Feature-Neighborhood-unification) | Partial | Minor drift | Branch `feat/contact-hazard-synthetic` only (`f2ab728`, `59bc7c5`). Conflicts with `dev`, which patched the old copies. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-02 |
| [Synthetic experiments](Feature-Synthetic-experiments) | Partial | Not assessed | Branch `feat/contact-hazard-synthetic` only. The notebook also has uncommitted changes that need uncommitted library code. | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-02 |

## Decisions

| Decision | Status | Date |
|---|---|---|
| [0001 One neighborhood implementation](Decision-0001-One-neighborhood-implementation) | Proposed | 2026-10-15 |

## Concepts

| Concept | Status | Updated |
|---|---|---|
| [More than two populations](Concept-More-than-two-populations) | Exploring | 2026-11-02 |

See also [Known limitations](Known-Limitations).
<!-- wiki:generated:end -->
