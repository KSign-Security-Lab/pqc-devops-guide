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
| Embedded | Cortex-M4, ≤ 256 KB RAM |
