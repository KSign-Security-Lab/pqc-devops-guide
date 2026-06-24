# Governance framework (draft)

> Status: draft

Governance decides which transitions happen, in which order, and who signs
off on the result.

## Roles

| Role | Responsibility |
|:--|:--|
| Transition owner | Drives one transition end to end |
| Security reviewer | Approves algorithm choices and exceptions |
| Platform owner | Approves resource impact |

## Decision records

```markdown
# D-<number>: <title>
Status: proposed | accepted | superseded
Context:
Decision:
Consequences:
Trace-IDs:
```

Decisions reference the Trace-IDs of the evidence they rely on; see [evidence chaining](../evidence/chaining.md).

## Exceptions

A transition that cannot meet the safety condition may proceed only with a
decision record approved by the security reviewer and the platform owner.
