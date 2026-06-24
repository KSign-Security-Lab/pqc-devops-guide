# Evidence chaining (draft)

> Status: draft

Every decision and stage result in the transition is recorded so it can be
traced later: who changed what, in which context, with which result.

## Identity-Context-Status (I-C-S)

| Part | Fields |
|:--|:--|
| Identity | actor, tool, tool version |
| Context | repository, commit, stage, inputs hash |
| Status | result, timestamp, output hash |

## Hash linking

Each record stores the hash of the previous record of the same transition,
forming a chain. Changing an old record breaks every later hash.

## Trace-ID

`<repo>:<transition-id>:<stage>:<run>` — for example
`payments-api:T-0042:C:2`. The Trace-ID is printed in CI logs and commit
trailers so a reader can jump from code to evidence.

## Example

```json
{
  "trace_id": "payments-api:T-0042:V:1",
  "identity": {"actor": "ci", "tool": "pqc-verify", "tool_version": "0.1"},
  "context": {"commit": "3f2a9c1", "stage": "V", "inputs": "sha256:…"},
  "status": {"result": "passed", "time": "…", "outputs": "sha256:…"},
  "prev": "sha256:…"
}
```

One chain is kept per transition (one Trace-ID prefix); chains are not merged across transitions.
