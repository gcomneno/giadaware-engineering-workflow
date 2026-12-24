# GEW Orchestration Boundary

Version: 0.1.0-draft
Status: Candidate architectural contract
Date: 2026-12-23
Mission: GEW-M002-D

## 1. Purpose

Define the boundary between GEW methodological governance
and the mechanisms used to coordinate engineering participants.

GEW must remain applicable without automated orchestration.

An orchestration engine is a replaceable realization
of coordination responsibilities, not the source
of GEW methodological authority.

## 2. Responsibility separation

GEW defines:

- engineering principles;
- functional role contracts;
- authority and authorization boundaries;
- specification and acceptance requirements;
- verification semantics;
- governed learning requirements.

An orchestrator may coordinate:

- participant selection and role assignment;
- task decomposition and scheduling;
- context distribution;
- bounded execution;
- checkpoint collection;
- oracle invocation;
- corrective feedback;
- escalation and termination;
- evidence collection.

Coordination does not confer additional authority.

## 3. Conceptual boundary

```mermaid
flowchart TD
    H[Human Authority]
    G[GEW Governance]
    O[Coordination Mechanism]
    I[Implementation Participants]
    V[Verification Participants]
    E[Independent Oracles]
    L[Learning Curator]

    H -->|Authorization| G
    G -->|Applicable contracts| O
    O -->|Bounded assignment| I
    O -->|Verification assignment| V
    I -->|Observable results| V
    E -->|Independent evidence| V
    V -->|Verdict and evidence| O
    O -->|Authorized correction| I
    O -->|Escalation| H
    O -->|Qualified observations| L
    L -->|Candidate knowledge| H
```

This diagram represents logical responsibilities.

It does not prescribe a runtime topology,
communication protocol, or implementation language.

## 4. Orchestration invariants

### GEW-O001 — Authority preservation

The orchestrator must not expand the authorization
granted to itself or to any participant.

### GEW-O002 — Specification integrity

The orchestrator must preserve applicable requirements,
constraints, non-goals, and acceptance criteria.

Proposed changes require the applicable decision authority.

### GEW-O003 — Contextual grounding

Distributed context must preserve relevant source
identity, applicability, authority, and unresolved conflicts.

Context availability must not be interpreted as authority.

### GEW-O004 — Role accountability

Assignments must identify the applicable role,
authorized scope, expected outcome, and evidence obligations.

Role composition must preserve required independence.

### GEW-O005 — Oracle integrity

The orchestrator must not substitute participant confidence
for independent verification.

It must not silently weaken or replace acceptance criteria
to obtain a successful verdict.

### GEW-O006 — Bounded correction

Corrective execution must remain within authorized scope,
resource limits, and termination conditions.

Failure evidence must be preserved.

### GEW-O007 — Explicit escalation

Unresolved authority, consequential scope changes,
unavailable verification, and exhausted correction budgets
must trigger appropriate escalation or qualified termination.

### GEW-O008 — Evidence preservation

The orchestration mechanism must preserve sufficient
evidence to reconstruct material actions, decisions,
verification results, and unresolved conditions.

### GEW-O009 — Controlled learning

Generated lessons, procedures, and requirements remain
candidates until promoted through applicable governance.

The orchestrator must not implicitly grant canonical authority.

### GEW-O010 — Implementation independence

GEW must not depend on a particular orchestration engine,
AI provider, model, or execution environment.

## 5. Self-scaffolding

Participants may construct their own reasoning strategies,
execution plans, and corrective approaches within the
authorized mission boundary.

Self-scaffolding must not be confused with self-authorization.

A participant may propose a different approach without
acquiring permission to change the governing specification.

The degree of procedural guidance may vary according to
risk, complexity, uncertainty, and demonstrated capability.

Whether greater reasoning autonomy improves engineering
outcomes remains an empirical question.

## 6. External orchestrator qualification

An external orchestration candidate should be assessed
against the following dimensions:

| Dimension | Required evidence |
| --- | --- |
| Authorization | Demonstrated preservation of operation boundaries |
| Specification | Preservation of requirements and acceptance criteria |
| Context | Traceable and applicable grounding |
| Roles | Explicit assignments and responsibility boundaries |
| Verification | Integration of appropriate independent oracles |
| Correction | Bounded feedback and termination |
| Escalation | Explicit handling of unresolved conditions |
| Evidence | Inspectable execution and verification records |
| Learning | No unauthorized canonical knowledge promotion |
| Portability | Replaceability without redefining GEW |

Assessment must distinguish:

- native support;
- support through an external adapter;
- support through human supervision;
- unsupported behavior;
- behavior not yet verified.

An architectural similarity is not evidence
of operational compatibility.

## 7. Ornith-loop

Ornith-loop is an external candidate for subsequent study.

Potential relevance includes self-scaffolding,
autonomous reasoning, corrective feedback,
and oracle-based verification.

Its suitability must be assessed against the
orchestration invariants defined in this document.

Possible outcomes include:

- no adoption;
- methodological adoption;
- selective component reuse;
- optional orchestration backend integration.

No integration decision is established by this document.

## 8. Qualification boundary

The orchestration invariants are candidate
methodological extensions derived from the GEW
authority, verification, lifecycle, and role models.

They are not evidence of an implemented orchestration
contract, adapter, runtime, or integrated platform.

Their acceptance requires semantic review.

Their operational effectiveness requires appropriate
implementation evidence and reproducible qualification.

## 9. Related documents

- ../methodology/principles.md
- ../methodology/authority-model.md
- ../methodology/engineering-lifecycle.md
- ../methodology/verification-model.md
- ../methodology/learning-model.md
- ../methodology/agent-role-model.md
- capability-maturity-matrix.md
