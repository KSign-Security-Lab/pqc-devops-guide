# Pipeline-as-Code (draft)

> Status: draft

The pipeline is stored in the application repository and calls reusable
stage definitions published by this project.

## GitHub Actions

```yaml
jobs:
  pqc-transition:
    uses: <org>/pqc-pipelines/.github/workflows/transition.yml@v0
    with:
      stages: D,R,C,A,V
      rules: rules/
```

## GitLab CI

```yaml
include:
  - project: <group>/pqc-pipelines
    file: transition.gitlab-ci.yml
variables:
  PQC_STAGES: "D,R,C,A,V"
```

## Webhooks

| Git event | Pipeline entry |
|:--|:--|
| `push` | incremental D + C |
| `pull_request` (opened, synchronize) | full stage sequence |
| `tag` | V with release profile |

## Open questions

- Jenkins: shared library or container step only?
- Where do stage results live when the CI system has no artifact store?
