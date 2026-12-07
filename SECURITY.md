# Security Policy

## Air-Gapped Design

- Every web tool in `docs/` enforces strict `Content-Security-Policy: default-src 'none'`.
- No `terraform.tfstate`, secret keys, or source files are ever transmitted over the network.
- `scripts/audit_opsgenie_tf.py` uses Python 3 standard library only and performs zero outbound network calls.

## Reporting Issues

Please open a minimal public issue without sharing private `.tfstate` contents or credentials.
