# CI architecture (draft)

> Status: draft

The transition stages run as CI jobs so every change is checked the same way
and leaves a record.

## Execution environment

Each stage runs in a pinned container image that contains the analysis
tools and every supported provider library. Images are versioned with the guide so a
past run can be reproduced.

## Triggers

| Trigger | Runs |
|:--|:--|
| Push to a feature branch | D and C on changed files |
| Pull request | all stages |
| Nightly schedule | full D over the default branch |

## Incremental analysis

Only files changed since the merge base are scanned on push and pull
request. A full scan runs nightly to catch rule updates.

## Secrets

Stage jobs need read access to the repository and write access to the
evidence store only. No signing keys are available to CI jobs.
