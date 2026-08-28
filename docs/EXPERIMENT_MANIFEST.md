# Experiment Manifest

This file is a compact operational record of the study.

## Backend

```text
backend = ibm_marrakesh
processor_family = IBM Quantum Heron
physical_qubits = 156
```

## Reference software

```text
Python = 3.10.x
Qiskit = 2.5.0
Qiskit IBM Runtime = 0.48.0
```

## Hardware characterization

Recorded calibration scope:

- 156 qubit property entries;
- T1;
- T2;
- readout error;
- initialization error where available;
- readout length;
- 704 directed two-qubit calibration entries;
- 176 unique physical CZ couplings.

A calibration-informed 8-qubit physical chain is used for the main hardware experiments.

## Circuit families

The study includes:

- GHZ circuits at multiple widths;
- repeated-layer depth experiments;
- folded circuits for ZNE;
- a QAOA/MaxCut application experiment.

## ZNE

Reference noise factors:

```text
λ = 1, 3, 5
```

The implementation uses global unitary folding.

## Sampling

The study evaluates finite-shot uncertainty and compares:

- uniform allocation;
- pilot-informed variance allocation.

The adaptive rule is intentionally treated as a baseline rather than as a claim of global optimality.

## Repetition

The hardware ZNE experiment uses repeated groups to estimate empirical variability.

## Additional mitigation/suppression

The workflow includes:

- dynamical decoupling;
- analytic readout-error correction.

## Budget

The hardware campaign was designed for an approximately 10-minute total QPU-time constraint.

Exact QPU execution time can vary with backend scheduling and runtime conditions. Do not infer a universal execution time from this manifest.

## Required provenance for a new run

A new hardware run should record:

```text
backend
job_id
calibration_timestamp_or_snapshot
software_versions
logical_circuit_identifier
physical_qubits
transpiled_depth
two_qubit_count
noise_factor
shots
repeat_id
observable
mitigation_method
```

## Status

This manifest describes the reference experiment. A reproduction on another backend, calibration epoch, or software version should be treated as a new experimental instance.
