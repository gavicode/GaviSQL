# Changelog

## Unreleased

- README and covers: the 6.8 to 0.1 second dashboard is a case from my day job, not part of this project, and no longer shows as its result.
- Irreversible customer anonymization (LGPD, art. 18) and batch invoice ingest procedures.
- Every script runs against a real SQL Server 2022 on every change.
- SQL and Python are checked by sqlfluff and ruff on every change.
- The automatic checks have read-only permissions and use fixed versions of the GitHub actions.
- Security policy with a private contact and an answer time, and a test rule for every change.

## 1.0.0 (2026-11-22)

First version: synthetic retail and warehouse schema, analytical queries, stored procedures,
diagnostics and access grants.
