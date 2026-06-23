# PIU profiling (draft)

> Status: draft

Before a PQC algorithm is rolled out we need to know what it costs on the
hardware it will run on. Each PIU is profiled once per hardware class.

## Metrics

| Metric | Unit |
|:--|:--|
| Latency per operation | µs (median, p99) |
| CPU cycles per operation | cycles |
| Peak stack | bytes |
| Peak heap | bytes |
| Code size | bytes |
| Key / ciphertext / signature size | bytes |

## Hardware classes

| Class | Example |
|:--|:--|
| Server | x86-64, ≥ 16 cores |
| Edge | ARMv8, 4 cores, ≤ 4 GB |
| Embedded | Cortex-M4, ≤ 256 KB RAM (ML-DSA may not fit without WCRR) |

## Method

Each operation runs in a warm loop for a fixed number of iterations after a
warm-up phase. Stack is measured by stack painting, heap by an allocator
hook. Results are stored per (PIU, hardware class, build flags).

## Safety condition

A deployment is considered safe when **A + B ≤ C**. Working meaning:
A = baseline resource use of the application, B = added cost of the PIU,
C = available capacity of the hardware class. Exact variable definitions are
an open question.
