| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2026-09-07 |
| Rationale source | From commit 42fee5c6 |
| Code | `tests/run_gui_tests.py` |

## Context
GUI tests crashed the interpreter on Windows with an access violation, leaving no traceback and losing the results of the whole run. The crash was attributed to whichever test happened to be running.

## Decision
CI runs each GUI test file in its own `pytest` process, through `tests/run_gui_tests.py`, and reports all failures at the end.

## Rationale
From the script's docstring, added in `42fee5c6` ("run tests differently to fix access violation errors once and for all"): "Qt state accumulates across tests in a way no fixture fully undoes". Closed widgets are deleted later, and their queued events can reach freed objects in a later test. "The individual hazards are worth fixing and are being fixed. The accumulation is what turns any one of them into a dead process."

## Alternatives
None recorded. `tests/conftest.py` also holds fixtures that stop leaked threads, and these work alongside this decision rather than replacing it.

## Consequences
- A crash fails one file and names it, while the other files still report.
- The GUI step starts a new process per file.
- A hazard between two files can no longer appear in CI, though it can for a developer running `pytest tests/gui` directly.

See [Test suite and CI](Feature-Test-suite-and-CI).
