# Contributing

Thank you for your interest in improving this research repository.

## Scope

Contributions should improve one or more of:

- reproducibility;
- numerical correctness;
- Qiskit compatibility;
- statistical analysis;
- documentation;
- testability;
- experiment provenance;
- offline analysis.

This repository is primarily an experimental research artifact. Changes to hardware-execution notebooks require additional care because they can alter QPU resource usage or invalidate comparisons with archived results.

## Before opening a pull request

Please:

1. Explain what changed and why.
2. Identify whether the change affects hardware execution or only offline analysis.
3. State the Qiskit / Runtime versions tested.
4. Run notebook syntax/structure validation.
5. Do not include API tokens, credentials, private data, or local environment files.
6. Avoid committing generated caches and unrelated large files.
7. If a result changes, document the affected figure/table/artifact.

## Hardware-execution changes

Do not submit a pull request that silently increases the QPU budget.

For hardware changes, document:

- backend;
- number of PUBs/circuits;
- shots;
- expected circuit depth;
- two-qubit gate count;
- whether calibration data are required;
- expected execution-time impact.

Offline simulation should be used to validate the logic before hardware execution.

## Research integrity

Do not alter a protocol solely to improve a headline metric after observing the hardware result.

If a methodological change changes a result, retain provenance and explain the change.

Negative or mixed results are valid research outcomes and should not be hidden.

## Style

Prefer:

- small, reviewable changes;
- explicit variable names;
- deterministic analysis where practical;
- documented random seeds for simulations;
- comments explaining non-obvious quantum/statistical choices.

Avoid:

- hard-coded credentials;
- hidden network calls;
- undocumented backend selection;
- unnecessary package dependencies;
- opaque post-processing that cannot be traced to saved inputs.
