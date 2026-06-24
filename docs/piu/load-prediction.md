# Load prediction (draft)

> Status: draft

Profiling covers the hardware we have. Load prediction estimates the cost on
hardware we have not measured yet.

## Hardware weights

Each hardware class gets a weight per metric, derived from a reference
benchmark. A prediction scales the measured value on the reference class by
the ratio of weights.

## Peak estimate

Peak demand = per-operation cost × expected concurrent operations, using the
p99 latency and peak memory figures rather than the median.

## Worst Condition Resource Reservation (WCRR)

On constrained devices memory for the worst case is reserved up front so a
PQC operation can never fail for lack of memory at run time.

The predicted values feed B in the safety condition described in the [profiling draft](./profiling.md).

Reference benchmark candidates: liboqs `speed_kem` / `speed_sig`, and SUPERCOP for embedded classes.
