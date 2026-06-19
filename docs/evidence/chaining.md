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
