| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Divergent |
| Availability | Released, with `tests/` larger on `dev` and this branch. Six test files have uncommitted changes. `test.yml` moved from `unittest` to `pytest` on `dev` and this branch, not in `v1.6.5`. |
| Verified at | `59bc7c5+dirty` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `.github/workflows/test.yml`, `tests/run_gui_tests.py`, `tests/conftest.py` |

## Summary
`tests/` holds library tests and `tests/gui/` holds Qt tests, 1128 test functions by `grep`. On every push, CI runs Full, Minimal and Pre-installed jobs on Linux and Windows with Python 3.9 to 3.11. The whole suite runs on Full jobs only, and GUI files run in a separate process each.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Run 39024595709 at `e5ce790` on `dev`: all 16 jobs success. Run 37377429896 at `a8c6139` (`v1.6.5`): success. Missing: run 39114832778 at the head of this branch `59bc7c5` failed, with `Test package` on Full 3.11 reporting 28 failed and 609 passed on Windows and 29 failed and 608 passed on Linux. 28 are in `test_data_cleaning_collapse.py`, and the 29th is a [hazard test](Feature-Hazard-model). `Test GUI` ran on no Full job. |
| Library API | N/A | Developer tooling. |
| GUI | N/A | Developer tooling. |
| Validation | N/A | Tests carry the validation of other features, rated on their pages. |
| Tests | Partial | `tests/run_gui_tests.py` finds files recursively and exits non-zero if any fails. Model downloads from Zenodo are cached across jobs, with the reasons in the comments of `test.yml`. Missing: no coverage is measured, so branches never reached are unknown. Four GUI files call `pytest.skip`; their conditions were not read. Not run locally. |
| User docs | Not assessed | `grep` finds no `pytest` or `run_gui_tests` in `docs/source`, and other developer notes were not searched. |
| Changelog | Not assessed | Entries on tests not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Test framework | Both folders | Minor drift | `pytest` runs everything on Full jobs, while Minimal jobs run `test_partial_install.py` under `unittest`. A comment in `test.yml` records that `unittest` silently skipped plain pytest files, so `v1.6.5` CI ran fewer tests than it appeared to. |
| Test collection | `tests/gui` | Minor drift | `tests/gui/verify_merge_logic.py` matches no collection pattern, and `tests/gui_state_test.py` imports Qt but runs in the library step. |
| Dependencies | `numpy==1.26.4` | Divergent | `requirements.txt` pins `numpy` and leaves `pandas` free. See TST-2. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| TST-1 | One failing Full job cancels the other Full jobs, as the matrices keep the default `fail-fast`. | At `59bc7c5`, only Full 3.11 reported, and the other Full jobs were cancelled. A red run says little about the other versions. | Read per-job results, and set `fail-fast: false` for a full picture. | Run 39114832778 | None |
| TST-2 | A new `pandas` release can break the suite, and installs, with no commit. | CI installed pandas 3.0.6 and `collapse_trajectories_by_status` raises `numeric_only accepts only Boolean values`. The fix is on `dev` only. Suspected: `v1.6.5` from PyPI fails the same way with a new pandas, because `main` has the old call and `setup.py` reads the free requirement. This would break track collapsing in the [Table explorer](Feature-Table-explorer). | Install `pandas<3`. | `data_cleaning.py` at `v1.6.5` and `origin/dev`, `requirements.txt`; the PyPI install itself was not run | None |
| TST-3 | `test_notebook_runs` (ADCC notebook) is deselected in CI, and part II of the synthetic notebook is skipped unless `CELLDETECTIVE_FULL_NOTEBOOKS` is set. | The API tutorial built from that notebook can break without CI noticing. | Run locally before a release. | `test.yml`, `tests/test_notebooks.py` | None |
| TST-4 | Only push events trigger CI, on Linux and Windows. | A pull request from a fork gets no run from this workflow. For macOS, see [PKG-2](Feature-Packaging-and-installation). | Run locally. | `test.yml`, `on: push` | None |

## Remaining work
1. Get CI green at the head of this branch by merging the `numeric_only` fix, so that `Test GUI` runs. See [Release 1.7.0](Release-1-7-0).
2. Ship that fix in a patch release or cap `pandas`, once TST-2 is confirmed with a real install.
3. Set `fail-fast: false`, and measure coverage on one job.
4. Run the ADCC notebook in CI, using the cached demo.
5. Rename or delete `verify_merge_logic.py`, and move `gui_state_test.py` under `tests/gui`.

## Related
[Decision 0008](Decision-0008-One-process-per-GUI-test-file), [Packaging and installation](Feature-Packaging-and-installation), [Demos and datasets](Feature-Demos-and-datasets), [GUI foundations](Feature-GUI-foundations), [Synthetic experiments](Feature-Synthetic-experiments)
