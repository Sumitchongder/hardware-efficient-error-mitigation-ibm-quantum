# Security Policy

## Supported scope

This repository contains research code and experiment artifacts. Security reports are especially important for:

- credential leakage;
- accidental API-token exposure;
- unsafe handling of local credential files;
- dependency vulnerabilities that materially affect execution;
- unintended network access.

## Do not disclose secrets publicly

Never open an issue containing:

- IBM Quantum API tokens;
- GitHub tokens;
- passwords;
- private keys;
- account credentials;
- private job data.

If a secret is exposed, revoke/rotate it immediately through the relevant service and then report the incident privately.

## Credential policy

Credentials are intentionally excluded from this repository.

Hardware notebooks should obtain credentials from the user's local IBM Quantum Runtime configuration rather than embedding secrets in source code.

## Dependency security

Keep the pinned quantum-software versions aligned with the tested environment. Review dependency updates before changing the reproducibility environment.
