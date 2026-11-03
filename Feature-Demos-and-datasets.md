| Field | Value |
|---|---|
| Type | Feature |
| Status | Partial |
| Consistency | Minor drift |
| Availability | Released: `processes/downloader.py` and `links/zenodo.json` are unchanged since `v1.6.5`. |
| Verified at | `59bc7c5` on `feat/contact-hazard-synthetic`, 2026-11-03 |
| Code | `celldetective/links/zenodo.json`, `celldetective/utils/downloaders.py`, `celldetective/processes/downloader.py`, `demos/ADCC_analysis_demo.ipynb` |

## Summary
21 archives on one Zenodo record: demo experiments, annotation datasets and models. A biologist opens a demo from **File > Open Demo**, as the [first experiment tutorial](https://celldetective.readthedocs.io/en/latest/first-experiment.html) does. The ADCC notebook shows the same pipeline from Python. How models are used is on [Model training](Feature-Model-training).

## Completeness
| Dimension | Rating | Evidence |
|---|---|---|
| Core behaviour | Partial | `download_spreading_assay_demo` and `download_cytotoxicity_assay_demo` fetch into a chosen folder. Downloads retry transient errors (`open_url_with_retries`), refuse truncated files (`check_download_complete`) and extract through a staging folder (`extract_zenodo_archive`). Missing: the ADCC notebook is not run in CI, see [TST-3](Feature-Test-suite-and-CI). Downloads were not run for this page. |
| Library API | Done | `download_zenodo_file` and `get_zenodo_files`, used by the notebook. Off the GUI thread it uses a console path. |
| GUI | Done | Menu actions in `InitWindow.py`, `GenericProgressWindow` for progress, errors returned through the queue by `DownloadProcess.run`. |
| Validation | N/A | Delivery of files, not a scientific estimate. |
| Tests | Partial | `tests/test_downloaders.py` covers interrupted extraction, truncated downloads and leftover staging folders with fakes. `tests/gui/test_downloader_thread_safety.py` covers the thread rule. Not run locally. Missing: no test named for it opens a demo from the menu. |
| User docs | Done | `first-experiment.rst` and `adcc-example.rst`. The menu path in the tutorial matches the `QAction` labels. |
| Changelog | Done | The `1.6.x` entry on interrupted downloads matches `extract_zenodo_archive`. |

## Consistency
| Aspect | Compared with | Rating | Evidence |
|---|---|---|---|
| Download routes | GUI and console | Minor drift | `DownloadProcess` and `download_url_to_file` differ but share `stream_url_to_file` and `extract_zenodo_archive`. |
| Where things go | [Decision 0006](Decision-0006-Models-in-the-package-folder) | Minor drift | Models and datasets go inside the package; a demo goes in a folder the user picks. |
| Bundled examples | Demos | Minor drift | `examples/demo` is tracked, but `grep` finds no use in `setup.py`, top-level docs pages or top-level tests. |

## Known limitations
| ID | Limitation | Impact | Workaround | Evidence | Target |
|---|---|---|---|---|---|
| DEM-1 | The record is pinned in a file inside the package (Zenodo 17068651, `v1.1.1.post2`, 2025-09-06). | A new or corrected model reaches users only with a software release. | Import a model file by hand. | `links/zenodo.json` | None |
| DEM-2 | The kind of each archive comes from the start of its name, and anything unrecognized counts as an event model. | A new archive with an unexpected name would be listed in the wrong place. `NucCond` and `lysis_*` already rely on this default. | Follow the existing prefixes. | `get_zenodo_files` | None |
| DEM-3 | Demos need internet access and Zenodo being up. | The tutorial cannot start offline. | Copy the demo folder from another machine. | `InitWindow.py`, `DownloadProcess` | None |

## Remaining work
1. Run the ADCC notebook in CI ([Test suite and CI](Feature-Test-suite-and-CI)).
2. Delete `examples/demo` or point to it from the docs.
3. Replace name-based categories with an explicit list.

## Related
[Model training](Feature-Model-training), [Decision 0006](Decision-0006-Models-in-the-package-folder), [Test suite and CI](Feature-Test-suite-and-CI), [Synthetic experiments](Feature-Synthetic-experiments), [Experiment projects](Feature-Experiment-projects)
