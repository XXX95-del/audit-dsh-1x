# Changelog

## 0.1.0

First public release of the DSH plugin build.

- Registers the `audit_run` tool through a profile patch (`dsh.bundle.patch`).
- Deterministic audit pipeline: signature scan + deterministic verification + arbitration;
  model proposals add recall only.
- Attestation: `attestId` + `payloadHash` per run; replay with zero model calls.
- Ed25519 license gate (`license.token` / `AUDIT_LICENSE_TOKEN` / `AUDIT_LICENSE_FILE`,
  `AUDIT_LICENSE_REQUIRED=1`).
- Closed-source build: obfuscated, self-contained package (no workspace or unpublished
  dependency resolution).

Artifact: `releases/audit-dsh-1x-0.1.0.tgz` (59 entries, 131,775 B)
SHA-256: `af88ab810e3a4f5d89a28428dd98e98676b2b44fc231e7479932bc011f7aed35`
