# Overview

> Status: draft

## Purpose

Moving to post-quantum cryptography (PQC) touches more than the algorithm
call itself. Applications, build pipelines and operations all need to know
which cryptography is in use, what it costs, and who decided to change it.
This guide describes how a DevOps organisation can run that transition as a
repeatable, verifiable process.

## Scope

In scope:

- An algorithm-neutral API boundary between application code and crypto libraries.
- A staged transition process that can run inside CI.
- Resource profiling of PQC implementations on target hardware.
- Evidence that links each change to a requirement and a verification result.

Not in scope:

- Designing or implementing new cryptographic primitives.
- Certification or conformance claims against any standard.

## Stakeholders

| Role | Interest |
|:--|:--|
| Application developers | Stable API, minimal code churn |
| DevOps / platform team | Pipelines that detect and validate crypto changes |
| Security team | Algorithm choices, migration priority, evidence |
| Operations | Resource impact on deployed hardware |

## Concern areas

1. **Crypto-agility** — API boundary and legacy-call mapping.
2. **CI integration** — where the transition runs and how it is triggered.
3. **PIU and resources** — profiling and load prediction.
4. **Trust and governance** — evidence and lifecycle decisions.

## Draft roadmap

| Quarter | Focus |
|:--|:--|
| Q2 | API, mapping rules, process stages |
| Q3 | CI integration, first profiling runs |
| Q4 | Evidence chain and governance pilot |

## Known inconsistencies

- Process, CI and evidence drafts use different stage labels.
- Evidence record fields are not yet referenced by the CI draft.
- The roadmap assumes one implementation team; Core is not set up yet.
