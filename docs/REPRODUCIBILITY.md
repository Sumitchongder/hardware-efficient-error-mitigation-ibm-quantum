# Reproducibility Guide

This document describes how to reproduce the analysis without changing the published hardware protocol.

## 1. Environment

The reference environment is:

- Python 3.10.x
- Qiskit 2.5.0
- Qiskit IBM Runtime 0.48.0

Install the repository's existing `requirements.txt` in a clean environment.

Do not install packages ad hoc inside the research notebooks unless the dependency is also documented in `requirements.txt`.

## 2. IBM Quantum credentials

Hardware execution requires an IBM Quantum account.

Configure credentials locally using the supported Qiskit IBM Runtime mechanism. Do not place the token in a notebook.

A notebook should be able to load an already configured service:

```python
from qiskit_ibm_runtime import QiskitRuntimeService
service = QiskitRuntimeService()
```

## 3. Execution order

Run the notebooks in their numbered order.

### Notebook 01

Purpose:

- inspect the selected IBM Quantum backend;
- collect the calibration snapshot;
- inspect connectivity;
- derive hardware-aware candidate placements.

### Notebook 02

Purpose:

- characterize finite-shot behavior;
- establish simulation baselines;
- compare sampling allocations;
- generate offline statistical results.

### Notebook 03

Purpose:

- construct the hardware experiment;
- transpile to the selected ISA;
- verify circuit depth and two-qubit counts;
- execute the budgeted hardware experiment.

### Notebook 04

Purpose:

- load saved hardware outputs;
- compute uncertainty and derived metrics;
- compare raw and mitigated estimates;
- generate figures/tables.

## 4. Hardware budget discipline

Before execution, inspect the experiment manifest.

The hardware campaign was designed around an approximately 10-minute QPU-time constraint. Re-running the entire campaign may not consume the same wall-clock/QPU time because backend scheduling and current calibration conditions can change.

Treat archived hardware results as the primary evidence for the associated study.

## 5. Calibration provenance

Calibration values are time-dependent.

A reproduction on a different day or backend should create a new calibration snapshot rather than silently overwriting the archived one.

The physical-qubit chain selected by the workflow is therefore a property of the recorded calibration context, not a universal best chain for all future runs.

## 6. Statistical reproducibility

Where random sampling is used in simulation, record the random seed.

For hardware data, preserve:

- backend name;
- job identifiers;
- execution timestamp where available;
- shot counts;
- circuit/noise-factor labels;
- calibration snapshot;
- software versions.

## 7. No post-hoc protocol tuning

Do not change the shot allocation, noise factors, circuit depth, observable, or mitigation model after inspecting the hardware result and then describe the modified experiment as the original experiment.

If an improved protocol is studied later, label it as a new experiment/version.

## 8. Hardware versus offline analysis

Anything that can be computed from saved counts or saved calibration data should be computed offline.

This reduces unnecessary QPU usage and makes the analysis easier to audit.
