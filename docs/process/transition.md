# Transition process (draft)

> Status: draft

The transition runs as a sequence of stages, each with defined inputs,
outputs and an exit check. Working title for the stage sequence: **D-R-C-A-V**.
Stage names below are placeholders until the team agrees on them.

## Stages

| Stage | Intent |
|:--|:--|
| D | Find cryptographic usage in the code base |
| R | Decide what must change and in which order |
| C | Rewrite calls to the SDC API |
| A | Apply the change to builds and deployments |
| V | Prove the result works and meets resource limits |

## Inputs and outputs

| Stage | Input | Output |
|:--|:--|:--|
| D | Source tree, mapping rules | Inventory of crypto call sites |
| R | Inventory, policy | Ordered change list |
| C | Change list | Patch set |
| A | Patch set | Build artefacts |
| V | Artefacts, PIU limits | Verification report (I-C-S record) |

## States

```text
pending → running → passed → next stage
               ↘ failed → rolled-back
```

A stage may be re-run; each run produces a new record.

## Failure handling

A failed stage stops the sequence unless it is marked advisory. The change set is rolled back to the
output of the last passed stage, and the failure record is kept as evidence.

## Evidence

Each stage emits one evidence record on exit (pass or fail). The record format
is defined in the evidence chaining draft.

Only stage C modifies source code; every other stage is read-only on the repository.
