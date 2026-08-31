# Hardware-Efficient Error Mitigation and Shot-Efficient Sampling on IBM Quantum Hardware

> A reproducible Qiskit study of finite-shot sampling, hardware-aware circuit placement, and error-mitigation behavior on a real IBM Quantum processor under a constrained QPU budget.

[![Qiskit](https://img.shields.io/badge/Qiskit-2.5.0-6929C4.svg)](https://www.ibm.com/quantum/qiskit)
[![IBM Quantum Runtime](https://img.shields.io/badge/IBM%20Quantum%20Runtime-0.48.0-0F62FE.svg)](https://www.ibm.com/quantum)
[![Hardware](https://img.shields.io/badge/hardware-IBM%20Quantum%20Heron-161616.svg)](https://www.ibm.com/quantum)
[![arXiv](https://img.shields.io/badge/arXiv-2608.28535-b31b1b.svg)](https://arxiv.org/abs/2608.28535)
[![License](https://img.shields.io/badge/code-Apache--2.0-blue.svg)](LICENSE)

## Associated Paper

**Hardware-Efficient Error Mitigation and Shot-Efficient Sampling on IBM Quantum Hardware**

**Author: Sumit Chongder (Indian Institute of Technology Jodhpur)**

**arXiv:2608.28535 [quant-ph] · Submitted 28 August 2026**

> This repository is the implementation and reproducibility companion to the associated research manuscript.

📄 **Paper:** https://arxiv.org/abs/2608.28535  
🔗 **DOI:** https://doi.org/10.48550/arXiv.2608.28535

The manuscript presents an experimental study of error mitigation and finite-shot sampling on superconducting quantum hardware under a constrained execution budget. It combines calibration-aware qubit selection, circuit-depth scaling, zero-noise extrapolation, dynamical decoupling, readout-error mitigation, repeated-shot estimation, and adaptive shot allocation across ideal simulation, noise-model simulation, and physical-device execution.

The study investigates how mitigation performance changes with circuit depth, effective noise scale, qubit connectivity, and measurement budget, using expectation-value error, mean-squared error, statistical uncertainty, and mitigation gain as evaluation metrics.

---

## What this repository is

This repository is the research implementation and experimental record accompanying the study of **sampling cost and error mitigation on physical quantum hardware**.

The central engineering question is deliberately narrow:

> **When the total number of hardware shots is fixed, when does mitigation justify its additional sampling cost?**

The repository treats hardware execution as a resource-constrained experiment rather than as a simulator demonstration. The workflow combines device characterization, calibration-aware qubit selection, finite-shot analysis, zero-noise extrapolation (ZNE), dynamical decoupling (DD), readout correction, repeated measurements, and uncertainty analysis.

The experiments were conducted on **IBM Quantum `ibm_marrakesh`** using **Qiskit 2.5.0** and **Qiskit IBM Runtime 0.48.0**.

## Research scope

The experimental workflow covers:

- physical-device calibration inspection;
- hardware-aware selection of an 8-qubit physical chain;
- single- and two-qubit error characterization;
- finite-shot expectation-value estimation;
- empirical shot-noise scaling;
- fixed-budget uniform versus adaptive shot allocation;
- ZNE using global unitary folding with noise factors λ = 1, 3, 5;
- dynamical decoupling;
- analytic readout-error correction;
- repeated hardware measurements and standard-error / confidence-interval analysis;
- GHZ size and depth scaling;
- a QAOA/MaxCut application-level experiment;
- comparison of hardware observations with ideal/noisy simulation.

The project intentionally reports both favorable and unfavorable regimes. It does **not** assume that a mitigation method must improve every observable or every shot budget.

## Repository map

```text
.
├── notebooks/
│   ├── 01_*.ipynb                 # device characterization / setup
│   ├── 02_*.ipynb                 # simulation and sampling studies
│   ├── 03_*.ipynb                 # hardware mitigation experiment
│   └── 04_*.ipynb                 # combined hardware analysis
│
├── figures/                       # generated publication figures
├── tables/                        # generated tables / CSV summaries
│
├── docs/
│   ├── REPRODUCIBILITY.md
│   ├── EXPERIMENT_MANIFEST.md
│   ├── DATA_AND_ARTIFACTS.md
│   └── RESEARCH_SCOPE.md
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   └── pull_request_template.md
│
├── .gitignore
├── requirements.txt
├── CITATION.cff
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CHANGELOG.md
└── LICENSE
```

> **Note:** Keep the existing `notebooks/`, `figures/`, `tables/`, `.gitignore`, and `requirements.txt` from the working project. The files in this starter package are complementary repository infrastructure; they are not a replacement for your experimental notebooks.

## Hardware and software

| Component | Configuration |
|---|---|
| Quantum processor | IBM Quantum `ibm_marrakesh` |
| Processor family | IBM Quantum Heron |
| Physical qubits | 156 |
| Qiskit | 2.5.0 |
| Qiskit IBM Runtime | 0.48.0 |
| Python | 3.10.x |
| Main mitigation | ZNE, λ = 1, 3, 5 |
| Additional techniques | DD + analytic readout correction |
| Hardware budget | approximately 10 minutes QPU time |

The calibration-derived hardware characterization includes 156 qubit records and 176 unique physical CZ couplings. Hardware experiments use a calibration-informed physical placement rather than an arbitrary logical-to-physical mapping.

## Experimental design

The project separates the workflow into four layers:

**01 — Characterize**

Inspect backend connectivity and calibration information, then construct hardware-aware candidate placements.

**02 — Quantify sampling**

Study finite-shot uncertainty and compare uniform and variance-informed allocation under matched total budgets.

**03 — Mitigate on hardware**

Execute raw, ZNE, DD, and readout-correction experiments on the selected physical hardware.

**04 — Analyze**

Combine simulation and hardware records, calculate uncertainty metrics, and generate the final figures/tables.

This separation is intentional: calibration, experiment generation, execution, and analysis are kept distinguishable so that post-processing does not silently change the hardware protocol.

## What the repository does not claim

This repository does **not** claim:

- universal superiority of ZNE;
- universal superiority of adaptive shot allocation;
- quantum advantage;
- fault tolerance;
- optimality of the tested allocation rule;
- generalization from one backend/calibration epoch to all IBM Quantum processors;
- that the implementation replaces IBM's production resilience stack.

The purpose is to provide a transparent, budget-matched experimental baseline and document where the tested methods help, fail, or become statistically unstable.

## Reproducibility

Hardware execution requires the user's own IBM Quantum credentials.

Credentials must **never** be stored in notebooks, source files, JSON files, Git history, or this repository.

A local Runtime session should be initialized through the user's configured IBM Quantum account, for example:

```python
from qiskit_ibm_runtime import QiskitRuntimeService

service = QiskitRuntimeService()
```

Do not commit calls containing a real API token.

See:

- [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md)
- [`docs/EXPERIMENT_MANIFEST.md`](docs/EXPERIMENT_MANIFEST.md)
- [`docs/DATA_AND_ARTIFACTS.md`](docs/DATA_AND_ARTIFACTS.md)

## Reading the results

The most important outputs are not single "best" numbers. Read the repository as a sequence:

1. **Calibration →** what hardware conditions were present?
2. **Sampling →** what uncertainty is expected for the available shots?
3. **Mitigation →** how does the estimator change?
4. **Cost →** how many shots/circuits were consumed?
5. **Uncertainty →** is an apparent improvement statistically meaningful?
6. **Failure regime →** where does mitigation stop being useful?

This structure is designed to make the experimental reasoning inspectable by researchers and engineers.

## Relationship to the manuscript

This repository is the **implementation and reproducibility companion** to the associated research manuscript. Repository documentation intentionally focuses on software usage, experiment provenance, artifact organization, and engineering decisions rather than reproducing the manuscript's prose, abstract, literature review, or full results narrative.

When the manuscript and repository evolve, the repository should preserve the exact experiment artifacts used for a reported result.

## Responsible use

IBM Quantum hardware is a shared research resource. Do not execute the hardware notebooks casually or repeatedly.

Before submitting a job:

- verify the target backend;
- verify the shot count;
- verify the number of PUBs/circuits;
- inspect transpiled depth and two-qubit count;
- confirm the expected QPU-time budget;
- ensure no credential is exposed;
- save the resulting job identifiers and metadata.

Offline analysis should be preferred whenever hardware execution is not required.

## Author

**Sumit Tapas Chongder**  
Indian Institute of Technology Jodhpur  
Department of Physics and Department of Computer Science & Engineering

## Citation

If you use the code or experimental protocol, please cite the repository using [`CITATION.cff`](CITATION.cff).

## License

Source code and repository tooling are released under the Apache License 2.0. See [`LICENSE`](LICENSE).

Research data, hardware records, and third-party materials remain subject to their respective terms and provenance. Do not infer that IBM Quantum hardware, services, trademarks, or third-party datasets are covered by this repository license.
