# Artifact Inventory

This file is intentionally separate from the manuscript. It records what the repository contains and how the pieces relate.

| Artifact | Role | Hardware required? |
|---|---|---|
| `notebooks/01_*.ipynb` | backend/calibration characterization | Yes for live refresh; archived data can support offline review |
| `notebooks/02_*.ipynb` | sampling and simulation analysis | No |
| `notebooks/03_*.ipynb` | hardware experiment construction/execution | Yes |
| `notebooks/04_*.ipynb` | combined analysis | No, if saved hardware outputs are present |
| `figures/` | rendered visual results | No |
| `tables/` | machine-readable summaries | No |
| `docs/` | reproducibility/provenance documentation | No |

The exact filenames of the existing notebooks and data artifacts are preserved from the experimental project rather than invented by this repository scaffold.
