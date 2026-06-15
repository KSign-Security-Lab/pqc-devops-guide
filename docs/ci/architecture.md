# CI architecture (draft)

> Status: draft

The transition stages run as CI jobs so every change is checked the same way
and leaves a record.

## Execution environment

Each stage runs in a pinned container image that contains the analysis
tools and every provider library. Images are versioned with the guide so a
past run can be reproduced.

## Triggers

| Trigger | Runs |
|:--|:--|
| Push to a feature branch | D and C on changed files |
| Pull request | all stages |
| Nightly schedule | full D over the whole repository |
