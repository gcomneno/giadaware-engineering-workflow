# GEW Engineering Lifecycle

Version: 0.1.0-draft
Status: Candidate specification
Date: 2026-12-23

## 1. Purpose

The GEW engineering lifecycle organizes engineering work
into bounded, specification-driven, evidence-oriented activities.

It is adaptive rather than strictly sequential.

Its purpose is to preserve engineering control while allowing
agents to exercise reasoning and operational autonomy within
explicitly authorized boundaries.

## 2. Engineering mission

A mission is a bounded unit of engineering work.

For substantive work, a mission should identify:

- a stable identifier;
- the intended outcome;
- applicable authoritative sources;
- the authorized scope;
- constraints and invariants;
- explicit non-goals;
- affected components and boundaries;
- expected verification evidence;
- acceptance and stop conditions.

The level of detail must be proportional to the complexity,
uncertainty, risk, and consequences of the work.

A mission may contain multiple dependent or independent
activities without requiring a separate approval for every
routine operation.

A mission is not itself a grant of unlimited authority.

For research missions, the [Critical Research Contract (CRC)](critical-research-contract.md)
adds an admission decision covering purpose, baseline, plausible
advantage, inexpensive falsification, stop conditions, and budget.
Evaluate it before substantive development or expansion of existing
research; a successful technical gate does not imply practical value.

## 3. Task modes

GEW distinguishes seven operational modes.

| Mode | Purpose |
| --- | --- |
| EXPLORE | Discover relevant knowledge and uncertainties. |
| AUDIT | Examine existing state, evidence, and compliance. |
| DESIGN | Define or revise a proposed engineering solution. |
| IMPLEMENT | Execute authorized changes. |
| REVIEW | Evaluate artifacts, decisions, and risks. |
| VERIFY | Establish evidence against acceptance criteria. |
| FORMALIZE | Incorporate accepted knowledge into its authoritative destination. |

The narrowest adequate mode should be selected.

Modes may be combined or revisited when justified.

Exploration, auditing, reviewing, and verification do not
implicitly authorize modifications to governed artifacts.

Design may produce candidate artifacts when authorized.

Implementation must remain within the applicable scope.

Formalization requires an accepted decision and an appropriate
authoritative destination.

## 4. Reference lifecycle

The following diagram describes a reference process,
not a mandatory sequence for every engineering activity.

```mermaid
flowchart TD
    A[Authorized engineering objective] --> B[Knowledge navigation]
    B --> C[Specification and design]
    C --> D[Bounded implementation]
    D --> E[Independent verification]
    E --> F{Gate verdict}
    F -->|PASS| G[Verified outcome]
    F -->|FAIL| H[Preserve evidence and investigate]
    H --> I{Correction authorized and feasible?}
    I -->|Yes| D
    I -->|No| J[Stop or escalate]
    F -->|Blocked or inconclusive| J
    G --> K[Acceptance by competent authority]
    K --> L[Governed learning]
    L --> M[Qualified closure]
```

Activities may return to earlier stages when new evidence
invalidates assumptions or reveals incomplete specifications.

Changes to accepted requirements or authority boundaries
require resolution by the competent authority.

## 5. Knowledge navigation

Before substantive implementation, the agent must obtain
sufficient relevant knowledge for the intended task.

This may include:

- repository-level instructions;
- accepted architectural decisions;
- applicable specifications and contracts;
- current implementation and repository state;
- focused tests and verification procedures;
- relevant historical evidence and lessons learned.

Context must be selected according to relevance, authority,
freshness, and the consequences of misunderstanding.

Exhaustive context collection is not a requirement.

Unresolved conflicts affecting the intended operation must
be investigated, qualified, or escalated.

## 6. Specification and design

Substantive implementation must be preceded by an adequate
description of the intended behavior and acceptance criteria.

Existing accepted specifications may satisfy this requirement.

A new specification document is not mandatory for every task.

Consequential architectural decisions must be distinguished
from routine implementation choices.

Exploration and experimental prototypes may operate under
explicitly limited hypotheses rather than production-level
specifications.

Experimental results must not be presented as production
qualification without appropriate additional evidence.

## 7. Bounded execution

Agents may determine implementation details within the
authorized scope and applicable engineering constraints.

The preferred change is the smallest coherent change that
satisfies the accepted objective.

Independent activities may be grouped.

Dependent activities must preserve their ordering and
preconditions.

Routine operational choices do not require repeated human
approval when authority has already been established.

Scope expansion, consequential design changes, and actions
outside existing authorization require explicit resolution.

Unexplained existing state must be preserved.

## 8. Checkpoints

A checkpoint records a meaningful engineering boundary.

It should capture, as applicable:

- mission and activity identifiers;
- current objective and scope;
- completed and pending activities;
- relevant artifact or revision identities;
- observed verification results;
- unresolved issues and blockers;
- the next authorized action.

Checkpoints support interruption, resumption, supervision,
and continuity across agents or sessions.

A checkpoint is not an authoritative substitute for current
repository state or accepted specifications.

Mutable information must be revalidated when necessary.

Checkpoint frequency should reflect meaningful engineering
boundaries rather than artificial fragmentation.

## 9. Gates and correction loops

A gate evaluates an explicit condition using relevant evidence.

GEW distinguishes:

- PASS: the stated condition has been demonstrated;
- FAIL: observed evidence contradicts the condition;
- BLOCKED: a necessary prerequisite is unavailable;
- NOT_RUN: the required verification has not been executed;
- INCONCLUSIVE: available evidence is insufficient.

A gate verdict applies only to its declared condition.

Passing an artifact integrity gate does not establish semantic
correctness or methodological acceptance.

When verification fails, the agent should preserve the evidence,
investigate the cause, apply an authorized correction, and
repeat the relevant verification.

Corrections must not silently weaken acceptance criteria.

Correction loops must remain bounded by applicable authority,
resources, and stop conditions.

## 10. Mission closure

Mission closure must distinguish:

- implementation status;
- verification status;
- semantic acceptance;
- persistence status;
- publication or deployment status;
- unresolved limitations.

Partial success must be preserved when independently supported.

A blocked publication does not invalidate an otherwise
verified local artifact.

A successful publication does not establish correctness.

Completion claims must remain limited to demonstrated outcomes.

## 11. Governed learning

Engineering activities may generate candidate lessons,
requirements, procedures, and architectural improvements.

These candidates must remain distinct from accepted knowledge.

Where required by the applicable governance contract,
a verified release milestone must trigger
an architectural retrospective.

Learning outcomes may be qualified, rejected, deferred,
or left unresolved.

Promotion into authoritative knowledge requires appropriate
review, approval, incorporation, and verification.

## 12. Orchestration independence

GEW does not require an automated agent orchestration engine.

Its lifecycle may be coordinated through human supervision,
interactive agent collaboration, scripted procedures, or
qualified orchestration software.

An orchestration engine must preserve applicable authority,
verification, checkpoint, and learning boundaries.

Automated execution must not be confused with methodological
compliance.

Compatibility with any particular orchestration engine
requires separate qualification.

## 13. Related principles

This specification applies GEW-I001 through GEW-I010.

The authority, verification, and learning models provide
further detail on their respective responsibilities.

Source traceability and empirical qualification are maintained
separately from this candidate specification.
