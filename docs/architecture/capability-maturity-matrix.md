# GEW Capability and Maturity Matrix

Version: 0.1.0-draft
Status: Candidate architectural assessment
Date: 2026-12-23
Mission: GEW-M002-D

## 1. Purpose

This document distinguishes methodological capabilities
from their concrete operational and software realization
within the GiadaWare ecosystem.

GEW is a methodology, not an already integrated
agentic software platform.

## 2. Assessment dimensions

Specification maturity:

| State | Meaning |
| --- | --- |
| DOCUMENTED | A relevant specification or contract exists. |
| EXPERIMENTAL | The specification remains exploratory or provisional. |
| CANDIDATE | A proposed capability or extension awaits acceptance. |
| UNESTABLISHED | A sufficient specification has not been established. |

Realization mode:

| State | Meaning |
| --- | --- |
| INTERACTIVE | Performed through human-agent collaboration. |
| SOFTWARE | A relevant software capability exists. |
| HYBRID | Human or agent judgment is combined with software mechanisms. |
| PARTIAL | Only part of the intended capability is realized. |
| NOT_ESTABLISHED | No sufficient implementation evidence was identified. |

These dimensions are independent.

They do not constitute a universal maturity ranking.

Software realization does not establish semantic
qualification, complete enforcement, or superior results.

## 3. Capability matrix

| ID | Capability | Specification | Realization | Reference component |
| --- | --- | --- | --- | --- |
| GEW-C001 | Human authorization and delegation | DOCUMENTED | INTERACTIVE | Personal Harness, operational contracts |
| GEW-C002 | Contextual knowledge navigation | EXPERIMENTAL | INTERACTIVE | KNA |
| GEW-C003 | Portable collaboration discipline | DOCUMENTED | INTERACTIVE | Personal Harness |
| GEW-C004 | Repository engineering governance | DOCUMENTED | HYBRID | Agent Standards, AGENTS.md |
| GEW-C005 | Specification and architectural design | DOCUMENTED | INTERACTIVE | Task Mode Contract, ADRs |
| GEW-C006 | Mission and checkpoint coordination | DOCUMENTED | INTERACTIVE | Operational engineering workflow |
| GEW-C007 | Bounded implementation and correction | DOCUMENTED | HYBRID | Agent Feedback Contract, repository tooling |
| GEW-C008 | Independent verification | DOCUMENTED | HYBRID | Agent Feedback Contract, tests and validators |
| GEW-C009 | Typed advisory AI capabilities | DOCUMENTED | SOFTWARE | GiadaWare AI |
| GEW-C010 | Deterministic validation of AI output | DOCUMENTED | SOFTWARE | GiadaWare AI |
| GEW-C011 | Runtime semantic qualification admission | CANDIDATE | NOT_ESTABLISHED | GiadaWare AI qualification design |
| GEW-C012 | Controlled requirement evolution | DOCUMENTED | INTERACTIVE | Requirement Lifecycle Contract |
| GEW-C013 | Reusable procedure qualification | DOCUMENTED | INTERACTIVE | Reusable Procedure Lifecycle Contract |
| GEW-C014 | Canonical lesson management | DOCUMENTED | SOFTWARE | LeLe Manager |
| GEW-C015 | Candidate lesson review and promotion | DOCUMENTED | HYBRID | LeLe Manager, LeLe workflow |
| GEW-C016 | Architectural release retrospective | DOCUMENTED | INTERACTIVE | Release Architectural LeLe Retrospective |
| GEW-C017 | Unified agent role taxonomy | CANDIDATE | PARTIAL | GEW Agent Role Model |
| GEW-C018 | Automated agent orchestration | CANDIDATE | NOT_ESTABLISHED | External or future orchestration mechanism |
| GEW-C019 | Integrated automated GEW platform | UNESTABLISHED | NOT_ESTABLISHED | No established integrated platform |

The matrix records the discovery assessment.

It does not establish exhaustive implementation coverage.

## 4. Component responsibilities

### Personal Harness

Provides portable interaction and collaboration discipline,
decision boundaries, continuity protocols, and evidence-driven
operational sequencing.

Its primary realization is interactive.

It is not an autonomous agent runtime.

### Knowledge Navigation Architecture

Provides a conceptual architecture for contextual authority,
source relationships, provenance, applicability, and conflicts.

The examined architecture remains experimental.

Its associated operational contracts have individual
authority and maturity states.

No universal automated navigation engine is assumed.

### Agent Standards

Provides repository-level engineering rules, reusable
AGENTS templates, and consolidated engineering practices.

Enforcement may combine human supervision, agent instructions,
repository checks, and software verification mechanisms.

Documented rules do not imply automatic enforcement.

### GiadaWare AI

Provides provider-independent advisory semantic capabilities,
typed outputs, and deterministic output validation.

It separates AI inference from authoritative application
decisions.

Semantic qualification admission is a design direction,
not an established runtime enforcement capability.

GiadaWare AI is not an agent orchestration engine.

### LeLe Manager

Provides local-first canonical lesson management,
review workflows, derived retrieval, and controlled
knowledge evolution.

It supports the GEW learning model without automatically
granting authority to agent-generated knowledge.

Its integration into an autonomous GEW lifecycle
has not been established.

### Agent orchestration

Current engineering activities may be coordinated through
human supervision and interactive agent collaboration.

A dedicated automated orchestration component has not
been established within the examined ecosystem.

## 5. Conceptual architecture

```mermaid
flowchart TD
    H[Human Authority]
    P[Personal Harness]
    K[Knowledge Navigation Architecture]
    C[Engineering Contracts and Specifications]
    O[Agent Coordination]
    A[Operational Participants]
    V[Independent Verification]
    L[Governed Learning]
    G[GiadaWare AI]
    M[LeLe Manager]
    X[Candidate Automated Orchestrator]

    H --> P
    P --> K
    K --> C
    C --> O
    O --> A
    A --> V
    V -->|Authorized correction| A
    V --> L
    A -. Optional advisory capabilities .-> G
    L -. Knowledge management .-> M
    X -. Candidate realization .-> O
```

This diagram represents conceptual responsibilities
and possible component relationships.

It is not a deployed system topology or evidence
of existing software integrations.

## 6. Orchestration gap

The principal identified architectural gap is dedicated
automated coordination of bounded agent responsibilities.

Potential orchestration capabilities include:

- role assignment;
- task decomposition;
- context distribution;
- capability restrictions;
- checkpoint coordination;
- oracle integration;
- bounded corrective feedback;
- escalation;
- evidence preservation.

These capabilities must respect the GEW authority,
verification, and learning models.

Automation must not silently transfer decision authority
from humans to orchestration software.

## 7. External orchestration candidates

Ornith-loop is an initial candidate for investigation.

Potential relevance concerns autonomous reasoning,
self-scaffolding, corrective feedback, and oracle-based
evaluation.

These potential relationships remain hypotheses
until evaluated against the actual external implementation.

No compatibility, adoption, integration, or comparative
superiority is established.

GEW does not require Ornith-loop or any other
specific orchestration engine.

## 8. Evidence limitations

The assessment derives from the GEW-M001 discovery
and subsequent documentary traceability work.

It distinguishes documented responsibilities from
identified software capabilities.

It does not establish:

- complete runtime enforcement of GEW principles;
- exhaustive software implementation coverage;
- automated interoperability between components;
- independent external qualification;
- comparative engineering effectiveness.

The Atelier Kit reference case and reproducibility
protocol provide subsequent qualification opportunities.

## 9. Assessment outcome

CAPABILITIES_IDENTIFIED: 19
AUTOMATED_ORCHESTRATION: NOT_ESTABLISHED
INTEGRATED_GEW_PLATFORM: NOT_ESTABLISHED
ORNITH_COMPATIBILITY: UNQUALIFIED
ASSESSMENT_STATUS: CANDIDATE

The absence of an established software implementation
must not be confused with the absence of an operational
methodology.
