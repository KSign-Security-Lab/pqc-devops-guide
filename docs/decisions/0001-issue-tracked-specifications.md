# D-0001: Track specifications as issues

Status: accepted

## Context

The drafts in `docs/` grew in parallel and drifted apart: the process,
CI and evidence drafts each assume different stage names and record formats,
and reviewers could not tell which parts were agreed. Implementation work is
about to start in a separate Core repository and needs a clear contract per
topic.

## Decision

- Each specification track gets one issue that states the deliverable and
  its acceptance criteria.
- A specification document is added only when its track is approved, and is
  linked from the README.
- The current drafts are retired; useful content is carried into the
  track issues.

## Consequences

- The repository is reduced to the README and project scaffold until the
  first track is approved.
- Core implements against approved tracks only.
