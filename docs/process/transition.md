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
