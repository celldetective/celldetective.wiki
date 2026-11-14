| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released: `setup.py`, `requirements.txt` and `__main__.py` are unchanged since `v1.6.5`. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `setup.py`, `requirements.txt`, `celldetective/__main__.py`, `.github/workflows/test.yml`, `.github/workflows/publish.yml` |

## Summary
Celldetective installs from PyPI, with an optional `[all]` extra for StarDist, Cellpose and TensorFlow, and starts with the `celldetective` command. A tag matching `v*` publishes to PyPI. CI tests full, minimal and pre-installed environments on Linux and Windows.

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | Entry point, splash and update check read in `__main__.py`. Missing: `check_update` compares versions by stripping non-digits, so `2.0.0` (`200`) reads as older than `1.10.0` (`1100`). |
| Library API | Done | `tests/test_partial_install.py` checks imports and clear failures with the extras absent. |
| GUI | N/A | Packaging has no window of its own. Start-up is covered in [Experiment projects](Feature-Experiment-projects). |
| Validation | N/A | No scientific output. |
| Tests | Done | Run 37377429896 at `a8c6139`: all 16 jobs succeeded, including Minimal and Pre-installed. Not run locally. |
| User docs | Partial | `reference/installation.rst` gives Python 3.9 to 3.11. Missing: `setup.py` has `python_requires=">=3.9"`, with no upper bound to match. |
| Changelog | Not assessed | Not traced. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Extras named in messages | `extras_require` | Minor drift | `cellpose_utils` suggests `celldetective[cellpose]`; `setup.py` defines only `tensorflow` and `all`. |
| Project metadata | README | Minor drift | `setup.py` has `description="description"`, and its `url` points to the personal account while `links/zenodo.json` names the organisation. |
| Runtime and development dependencies | Each other | Minor drift | `requirements.txt` feeds `install_requires` and includes `sphinx`, `nbsphinx`, `pytest` and `pytest-qt`. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| PKG-1 | Tested on Python 3.9 to 3.11 only, while pip accepts newer versions. | Suspected: `[all]` cannot resolve on 3.12 because of `tensorflow~=2.15.0`. Not attempted. | Use the documented versions. | `setup.py`, matrix in `test.yml` | None |
| PKG-2 | macOS is not tested. | Behaviour there is unknown. | None. | `test.yml` | None |
| PKG-3 | The base install has no deep learning backend. | Model segmentation and event models are unavailable. Threshold pipelines merge without it since [SEG-1](Feature-Segmentation) was fixed. | Install `[all]`. | `setup.py`, `requirements.txt` | None |

## Remaining work
1. Fix the message naming a missing extra, or add that extra.
2. Compare versions with `packaging.version` in `check_update`.
3. Set an upper bound on `python_requires`, or test newer versions.
4. Fill in the description, and move documentation and test tools to extras.

## Related
[Test suite and CI](Feature-Test-suite-and-CI), [Model training](Feature-Model-training), [Segmentation](Feature-Segmentation), [Release 1.7.0](Release-1-7-0)
