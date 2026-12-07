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

Artifact: `releases/audit-dsh-1x-0.1.0.tgz` (59 entries, 132,423 B)
SHA-256: `67dd0e0b732169eb958e3fbd96f883fd52d9aade1712ec89abd8d8b04631de49`
