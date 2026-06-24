# Glossary

> Status: draft. Terms are added as the drafts need them and kept in order of first use.

**PQC** — Post-quantum cryptography: algorithms believed to resist attacks by
large-scale quantum computers (for example ML-KEM and ML-DSA).

**PIU** — PQC Implementation Unit: one concrete implementation of a PQC
algorithm on one platform, the unit we profile and reason about.

**SDC** — The standardised crypto API that applications call instead of a
specific library.

**Crypto-agility** — The ability to change algorithms or implementations
without rewriting the application code that uses them.

**Provider** — A cryptographic library (OpenSSL, liboqs, ...) that performs
operations behind the SDC API.

**WCRR** — Worst Condition Resource Reservation: reserving the worst-case
resources of an operation in advance.

**I-C-S** — Identity-Context-Status, the three parts of an evidence record.

**Trace-ID** — Identifier that links code changes, CI runs and evidence
records of one transition.
