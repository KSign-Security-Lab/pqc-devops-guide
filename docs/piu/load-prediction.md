# Load prediction (draft)

> Status: draft

Profiling covers the hardware we have. Load prediction estimates the cost on
hardware we have not measured yet.

## Hardware weights

Each hardware class gets a weight per metric, derived from a reference
benchmark. A prediction scales the measured value on the reference class by
the ratio of weights.
