| Field | Value |
|---|---|
| Type | Release |
| Status | Planning |
| Version | 1.7.0 |
| Base | `v1.6.5` |
| Updated | 2026-11-02 |

## Goal
Proposed: bring the contact analysis work (hazard model, contact survival, attraction tests) to biologists, on one neighborhood implementation, together with the annotator refactor and fixes waiting on `dev`.

Version and scope are proposals awaiting the maintainer's decision.

## Where things stand
Checked at `59bc7c5` on `feat/contact-hazard-synthetic`, with uncommitted changes in the tree, on 2026-11-02.

| Line | Against `v1.6.5` | Contents | CI |
|---|---|---|---|
| `main` | 0 commits; it is the tag (`a8c6139`) | Nothing unreleased | Not checked |
| `dev` (`e5ce790`) | 10 commits | Annotator and viewer refactor (#41), event status fixes, pandas 3 fix, 2 px fix, neighborhood test coverage | All 16 jobs success (run 39024595709) |
| `feat/contact-hazard-synthetic` (`59bc7c5`) | 18 commits; 82 files, +14942/-7900 against `main` | Hazard model, episodes, synthetic movies, attraction tests, neighborhood unification, older annotator refactor | Failure (run 39114832778) |
| Working tree on that branch | 21 modified files, +2938/-446, and 3 new files, still changing on 2026-11-02 | Lag scan, delay range, event rates, contact survival, encounters, more attraction tests, spatial relations window | Never run |

The branch lacks 2 commits of `main`: the v1.6.5 merge and a docs commit (`1ea4333`). They merge without conflict. Since the tag, the branch shares only `42c45bd` with `dev`, and `dev` has 9 commits it lacks. No pull request exists for this branch.

## Scope
| Item | Commitment | State | Notes |
|---|---|---|---|
| Fixes on `dev`: pandas 3 collapse, class 2 status, extrapolated rows, 2 px names | Must | Partial | Bug fixes, no feature page. Done on `dev` and CI green; not yet on `main`. The pandas fix also clears most of this branch's CI failures. |
| [Annotators and viewers](Feature-Annotators-and-viewers) | Must | Partial | Complete on `dev` apart from a docs check. Comes with `dev`. |
| [Neighborhood unification](Feature-Neighborhood-unification) | Must | Partial | Everything else computes on it. Needs the `dev` tests run against it. |
| [Synthetic experiments](Feature-Synthetic-experiments) | Must | Partial | The test oracle of the items around it. Full notebook not run. |
| [Hazard model](Feature-Hazard-model), committed core and contact episodes | Must | Partial | The point of the release. Blocked on the unexplained null test failure. |
| [Hazard model](Feature-Hazard-model), lag scan, delay range, event rates | Should | Partial | Uncommitted. Part of the working tree block below. |
| [Contact survival](Feature-Contact-survival): exposure, cure model, encounters | Should | Partial | Uncommitted, never in CI. |
| [Attraction tests](Feature-Attraction-tests): library and spatial relations window | Should | Partial | Mostly uncommitted, never in CI. |
| Mask-contact distance viewer (`ContactEdgeVisualizer`) | Should | Partial | Committed. Described in [Neighborhoods and pairs](Feature-Neighborhoods-and-pairs). `contour_viewer.py` conflicts with `dev`, so it must survive the merge. |
| Refuse or warn on a condition covariate with a baseline per the same well ([HAZ-4](Feature-Hazard-model)), and correct the guide's note | Must | Not started | Otherwise the window can return "no clear effect" for a real effect, with no warning. |
| Decide how wells and positions enter the intervals ([HAZ-1](Feature-Hazard-model)) | Must | Not started | The decision is required; the implementation may be scoped after it. Until then the docs must warn against concluding on conditions from these intervals. |
| Warn when a neighborhood is missing from a selected position ([HAZ-8](Feature-Hazard-model)) | Should | Not started | Such a position currently counts as never in contact. |
| [Default tracker](Concept-Default-tracker): trackpy in the settings window | Should | Not started | Targeted at this release by the maintainer. The option is not chosen yet. Comes with the µm columns ([TRK-5](Feature-Tracking)) and a comparison of the trackers. |
| Progress and cancel for long hazard and spatial fits ([HAZ-16](Feature-Hazard-model)) | Stretch | Not started | Useful, not a condition for shipping. |
| `fableAudits` | Out | Not started | See Deferred. |
| `btrackOptimization` | Out | In progress | See Deferred. |

The uncommitted Should items depend on each other: the working tree notebook imports `fit_hazard_per_lag`, `event_rates`, `fit_cure_model` and `contact_exposure`. Dropping one means editing the notebook, guides and CHANGELOG too.

## Version
Proposed: **1.7.0**. By SemVer, new public modules (`celldetective.hazard`, `celldetective.attraction`) and windows make it a minor release.

One thing to weigh: `celldetective.neighborhood.sign` exists on `main` and is gone on this branch, with no importer in the repo. Strictly, that removes a public-named function. Proposed reading: too small to justify 2.0, so note it in the CHANGELOG or restore it. The comparison of top-level names covered `neighborhood.py`, `compute_neighborhood.py` and `relative_measurements.py` only. Output changes (2 px column names, class 2 status) are fixes, and old tables keep their values until recomputed.

## Holding it back
In order of what unblocks what:

1. **Uncommitted work.** About 2900 changed lines and 3 new files exist only in one working tree, and part of it is still being edited. CI has never seen them, no branch holds a copy, and the working tree CHANGELOG already advertises them.
2. **`dev` and this branch have diverged.** A dry-run merge gives 12 conflicting files: `CHANGELOG.md`, 6 annotator files (`annotator_common.py`, `base_annotator.py`, `event_annotator.py`, `interactive_timeseries_viewer.py`, `measure_annotator.py`, `pair_event_annotator.py`), 3 viewers (`base_viewer.py`, `contour_viewer.py`, `spot_detection_viewer.py`), `neighborhood.py` and `compute_neighborhood.py`. Merging this branch straight into `main` shows no conflict, but would leave out the `dev` fixes and ship the older annotators.
3. **CI is red at `59bc7c5`**, for two different reasons:
   - 28 failures in `tests/test_data_cleaning_collapse.py` (`numeric_only accepts only Boolean values`) on Linux and Windows Full 3.11, where CI installed pandas 3.0.6. The fix is on `dev` only, and the dry-run merge keeps it. Expected to clear, not yet shown.
   - `tests/test_hazard.py::test_contact_independent_deaths_do_not` on Linux Full 3.11: `ci_lower` 1.30 where deaths are independent of contacts. It passed on Windows in the same run. **The `dev` merge has no evident reason to fix this.** It is the check that the model does not report an effect that is not there, so it needs an explanation before this model ships. It asserts a single seed with about 7 deaths, and a separate run found 0 of 40 null seeds claiming an effect (check N on [Hazard model](Feature-Hazard-model)), so the test looks fragile rather than the model wrong. Why that seed differs between platforms is unknown.
4. **What CI has not shown at this commit.** Because `Test package` failed, `Test GUI` was skipped on both Full 3.11 jobs, and all Full 3.9 and 3.10 jobs were cancelled. The hazard, batch progress and contact windows have no GUI test result at `59bc7c5`, and there is no Full result on Python 3.9 or 3.10, though `setup.py` allows Python 3.9.
5. **Unproven combination.** The `dev` neighborhood tests have never run against the unified implementation. The names they import exist there, but their results are unknown.
6. **Docs.** `celldetective.hazard` is missing from `docs/source/API.rst`, and the `documentation-writer` pass has not happened.
7. **Hazard results that mislead without warning.** On simulated data, a condition with a baseline per the same well returns "no clear effect" at a true hazard ratio of 4, and treating wells as independent cells gave a false effect in 34 of 100 runs against 5 of 100 ([HAZ-4, HAZ-1](Feature-Hazard-model)). These need fixing or an explicit decision.
8. **No real data check found.** All validation found in the repo is synthetic. Whether the maintainer has checked real data elsewhere is unknown.

Tests were not run for this page, because the repo stayed read-only during planning. Test results above come from GitHub Actions.

## Proposed path
1. Commit and push the working tree on this branch, in separate commits per feature.
2. Merge `dev` into this branch. For annotators and viewers take `dev`, and re-apply the mask-contact viewer in `contour_viewer.py`. For neighborhoods take this branch, and check the 2 px names. Combine both `[Unreleased]` sections.
3. Get all 16 CI jobs to complete.
4. Investigate the hazard null failure.
5. Decide the freeze: anything in the Should block not green by then is cut, along with its CHANGELOG, guide and notebook parts.
6. Pull request into `dev`, then `dev` into `main`, then tag. Any pushed `v*` tag publishes to PyPI, including a beta such as `v1.7.0b1`.

## Exit criteria
- [ ] No uncommitted release work: `git status` clean apart from local files such as `.vscode/`
- [ ] `dev` fully contained in the release branch (`git rev-list --count <release>..dev` is 0)
- [ ] CI green on the release branch: all 16 jobs `success`, none `cancelled`, `Test GUI` run on every Full job
- [ ] `test_contact_independent_deaths_do_not` explained, with a false positive rate over many seeds recorded on the [Hazard model](Feature-Hazard-model) page
- [ ] `tests/test_neighborhood.py` from `dev` passes against the unified implementation
- [ ] `tests/test_notebooks.py` passes once with `CELLDETECTIVE_FULL_NOTEBOOKS=1`
- [ ] `celldetective.hazard` in `docs/source/API.rst`, and docs pass by `documentation-writer`
- [ ] CHANGELOG section complete and dated, merged from both lines, including the `sign` decision
- [ ] A condition covariate with a baseline per the same well is refused or warned about in the hazard window, with a test
- [ ] The decision on wells and positions as replicates is recorded as a `Decision-` page, with the docs matching it
- [ ] Hazard, survival and spatial windows opened on one real experiment by the maintainer
- [ ] All Must items `Done` on their pages, or a gap explicitly accepted by the maintainer

## Deferred
- `fableAudits` (26 commits ahead of `main`, 126 behind, last commit 2026-06-21): refactoring, a segmentation refactor and a metadata config editor. Too far behind and too broad to add to a release already carrying a large merge. Contents not assessed; the metadata editor may deserve its own look.
- `btrackOptimization` (1 commit ahead, 172 behind, 2026-04-08): its commit is marked wip.
- `origin/deleteItemInCombobox` (1 commit ahead, 433 behind, 2025-10-20): stale, not assessed.
- `patch1.4`: old maintenance line, not assessed.
- `origin/x3KXRi2Fr1y9mobm` and `port/fableaudits-safe-fixes`: 0 commits ahead of `main`, so nothing to ship.
- `test/neighborhood-coverage`: appears superseded by `dev`; its one extra commit has the same subject as `e5ce790`.
- `backup/feat-contact-hazard-synthetic-pre-squash`: appears to be a copy of this branch from before a squash. Not release content, and it does not hold the uncommitted work.

## Risks
- **Every neighborhood result depends on rewritten code.** A silent change would reach all downstream tables. The simulator oracle lowers this risk but does not cover real data.
- **Merge error in the annotators.** Taking the wrong side of a conflict silently brings back bugs that `dev` fixed.
- **Scientific credibility.** A hazard window that reports contact effects where there are none, or none where there are, would mislead users without any error. Hence the null test and the HAZ-1 and HAZ-4 exit criteria.
- **Mixed tables.** Old tables keep old class 2 status and old 2 px names until recomputed. Mention it prominently in the release notes.
- **Unpinned pandas.** `requirements.txt` leaves `pandas` unpinned. `v1.6.5` lacks the collapse fix, so users on pandas 3 are probably affected today. A patch release of the `dev` fixes could be a separate decision.
- **Size.** A Should block never seen by CI could delay the Must items, which is why it has a cut rule.

## Outcome
