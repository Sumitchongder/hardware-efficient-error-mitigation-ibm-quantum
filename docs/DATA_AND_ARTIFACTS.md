# Data and Artifact Guide

## Artifact classes

### `figures/`

Publication-ready plots generated from the notebooks.

Recommended naming convention:

```text
fig_<topic>_<variant>.png
fig_<topic>_<variant>.pdf
```

Keep source data separate from rendered figures.

### `tables/`

Machine-readable result summaries.

Prefer:

- CSV for tabular data;
- UTF-8 text;
- explicit units in column names;
- one row per experimental condition.

### `notebooks/`

The notebooks contain the executable research workflow.

Keep the numbered order stable once the experiment is released.

## Hardware records

Hardware result files should preserve the relationship between:

- job;
- circuit;
- noise factor;
- shot allocation;
- repeat;
- observable.

Do not rename result files in a way that removes this provenance.

## Large files

Avoid committing large binary dumps merely for convenience.

If a future artifact exceeds practical GitHub limits, use an appropriate research data archive and store the persistent identifier in this repository.

## Sensitive material

Never commit:

- API credentials;
- local `.env` files;
- private cloud configuration;
- personal authentication files.

## Derived versus primary data

When possible, distinguish:

**Primary**
- calibration snapshots;
- raw hardware count records;
- job metadata.

**Derived**
- expectation values;
- MSE;
- confidence intervals;
- plots;
- summary tables.

Derived results should be reproducible from the primary artifacts and analysis notebooks.
