# Research Scope and Claims

## Intended claim

The repository supports a **device- and circuit-specific experimental assessment** of finite-shot sampling and error mitigation under a constrained hardware budget.

## What is being tested

The study asks whether allocating a fixed number of measurement shots according to observed variance can improve the final ZNE estimator relative to uniform allocation.

The answer is evaluated empirically rather than assumed.

## What is not being proposed

The repository does not introduce:

- a new fundamental error-mitigation theorem;
- a universally optimal shot-allocation algorithm;
- a replacement for IBM's production resilience implementation;
- a general quantum-advantage result.

The adaptive strategy is a transparent baseline based on variance information.

## Why negative results matter

A mitigation method can reduce systematic error while increasing statistical variance. With a fixed total budget, the net MSE can therefore improve, remain similar, or become worse.

The repository preserves this distinction instead of selecting only favorable cases.

## Generalization boundary

The reference hardware evidence comes from:

```text
ibm_marrakesh
one recorded calibration context
approximately 10 minutes of QPU execution
```

Results should therefore be interpreted as evidence about the tested device, circuit families, and budget—not as universal performance claims about all quantum processors.

## Research integrity

Any future extension should preserve:

1. protocol version;
2. software environment;
3. calibration provenance;
4. shot budget;
5. hardware job identifiers;
6. analysis version.

Changes to any of these should be visible in the experiment record.
