| Field | Value |
|---|---|
| Type | Decision |
| Status | Accepted |
| Date | 2023-07-13 |
| Rationale source | Stated by maintainer |
| Code | `celldetective/utils/model_loaders.py`, `celldetective/utils/downloaders.py`, `setup.py` |

The date is the earliest commit found with a file in `celldetective/models` (`7198c9cc`, a tracking configuration).

## Context
Segmentation and event models, and tracking configurations, have to reach users along with the software.

## Decision
Models live inside the package, in `celldetective/models`, and datasets in `celldetective/datasets`.

## Rationale
From the maintainer: a way was needed to ship them that follows the code. The maintainer adds that it could have been done differently.

## Alternatives
None recorded at the time.

## Consequences
- A model is found relative to the installed code, with no setting for users to manage.
- Since `27d2b110` (2024-02-20), weights are downloaded from Zenodo into the same folders. The repository now tracks only placeholders and tracking configurations, so the models no longer follow the code as files, only as a location.
- Models belong to an environment rather than to a project or user ([TRN-1](Feature-Model-training)).
- A channel mapping saved in the GUI is written in the package and applies to every experiment ([SEG-3](Feature-Segmentation)).
- The folder must be writable, including to save trained models.

Moving the folder has not been proposed. It would need a migration for models already trained, and a new page if taken up.

See [Model training](Feature-Model-training) and [Packaging and installation](Feature-Packaging-and-installation).
