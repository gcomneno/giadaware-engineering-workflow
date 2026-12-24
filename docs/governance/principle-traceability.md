# GEW Principle Traceability

Version: 0.1.0-draft
Status: Candidate traceability assessment
Date: 2026-12-23

## 1. Purpose

This document identifies the documentary origins of the
foundational GEW principles.

Documentary provenance must remain distinct from semantic
acceptance, implementation maturity, empirical qualification,
and comparative effectiveness.

## 2. Classification

| Classification | Meaning |
| --- | --- |
| INHERITED | A principle substantially derived from an existing source. |
| SYNTHESIZED | A principle consolidated from multiple existing sources. |
| EXTENSION | A newly proposed methodological contribution. |
| UNRESOLVED | Documentary provenance or justification remains insufficient. |

These classifications describe methodological provenance.

They do not establish implementation or empirical validity.

## 3. Source registry

| ID | Source | Accessibility |
| --- | --- | --- |
| SRC-001 | Knowledge Navigation Architecture v0.2 | Internal baseline |
| SRC-002 | Context Engineering Contract v0.1 | Internal baseline |
| SRC-003 | Agent Feedback Contract v0.1 | Internal baseline |
| SRC-004 | Task Mode Contract v0.1 | Internal baseline |
| SRC-005 | Requirement Lifecycle Contract v0.1 | Internal baseline |
| SRC-006 | Reusable Procedure Lifecycle Contract v0.1 | Internal baseline |
| SRC-007 | Personal Harness | Internal baseline |
| SRC-008 | Agent Standards: COMMON extraction and AGENTS template | Internal baseline |
| SRC-009 | GiadaWare AI: README and architecture | Public repository |
| SRC-010 | LeLe workflow and release architectural retrospective | Internal baseline |
| SRC-011 | LeLe Manager: lifecycle and knowledge governance ADRs | Public repository |

Internal baseline means that the source was examined during
discovery and identified in a versioned source inventory.

It does not mean that an external reader can currently
inspect that source.

Nine of the eleven source groups remain internal.
The source registry is retained internally and is not
included in the public GEW repository.

Selective publication of internal methodological sources
requires a separately reviewed publication boundary.

## 4. Principle traceability matrix

| Principle | Sources | Classification |
| --- | --- | --- |
| GEW-I001 | SRC-001, SRC-008, SRC-009 | SYNTHESIZED |
| GEW-I002 | SRC-009 | INHERITED |
| GEW-I003 | SRC-001, SRC-002 | INHERITED |
| GEW-I004 | SRC-004, SRC-008 | SYNTHESIZED |
| GEW-I005 | SRC-003, SRC-008 | INHERITED |
| GEW-I006 | SRC-003 | INHERITED |
| GEW-I007 | SRC-007, SRC-008 | SYNTHESIZED |
| GEW-I008 | SRC-006 | INHERITED |
| GEW-I009 | SRC-005, SRC-010, SRC-011 | SYNTHESIZED |
| GEW-I010 | SRC-001, SRC-002 | INHERITED |

All classifications remain subject to semantic review.

## 5. Derivation rationale

### GEW-I001 — Capability is not authority

Consolidates contextual authority, bounded agent operations,
and the separation between AI capabilities and authorization.

### GEW-I002 — AI output is data, never authority

Directly reflects the advisory architecture of GiadaWare AI
and its separation between inference and authoritative
software decisions.

### GEW-I003 — Context is not authority

Reflects KNA contextual authority and the Context Engineering
Contract's distinction between authoritative sources,
working evidence, and historical recollection.

### GEW-I004 — Specification precedes substantive implementation

Consolidates task-mode boundaries, repository orientation,
accepted architectural constraints, intended outcomes,
and proportional verification requirements.

The generalized GEW formulation requires semantic review.

### GEW-I005 — Evidence precedes completion claims

Reflects existing requirements to distinguish observed
verification results from unsupported completion assertions.

### GEW-I006 — Verification requires an independent oracle

Directly reflects the Agent Feedback Contract's cycle:

agent action, observable result, independent oracle,
correction loop, verified result.

### GEW-I007 — Autonomy does not imply authorization

Consolidates bounded delegation, consequential decision
boundaries, repository governance, and proportional
human supervision.

### GEW-I008 — Verified once does not imply universally valid

Reflects the Reusable Procedure Lifecycle Contract's
requirements for contextual applicability, qualification,
approval, and revalidation.

### GEW-I009 — Learning does not imply automatic knowledge promotion

Consolidates controlled requirement evolution,
lesson qualification, architectural retrospectives,
and canonical knowledge governance.

### GEW-I010 — Unresolved knowledge remains unresolved

Reflects KNA's treatment of unresolved knowledge,
contextual authority conflicts, and insufficient evidence.

## 6. Public source references

GiadaWare AI:

https://github.com/gcomneno/giadaware-ai

Discovery baseline:

daa07b14bfd38ec049619881ea53546f44b2f27c

Relevant documents:

- [README.md](https://github.com/gcomneno/giadaware-ai/blob/daa07b14bfd38ec049619881ea53546f44b2f27c/README.md)
- [docs/ARCHITECTURE.md](https://github.com/gcomneno/giadaware-ai/blob/daa07b14bfd38ec049619881ea53546f44b2f27c/docs/ARCHITECTURE.md)
- [docs/BACKEND-CONTRACT.md](https://github.com/gcomneno/giadaware-ai/blob/daa07b14bfd38ec049619881ea53546f44b2f27c/docs/BACKEND-CONTRACT.md)

LeLe Manager:

https://github.com/gcomneno/lele-manager

Discovery baseline:

800ada85de8d0d8fa0372000380283a3366e74a9

Relevant documents:

- [docs/adr/0007-lesson-lifecycle.md](https://github.com/gcomneno/lele-manager/blob/800ada85de8d0d8fa0372000380283a3366e74a9/docs/adr/0007-lesson-lifecycle.md)
- [docs/adr/0008-lesson-revision-history.md](https://github.com/gcomneno/lele-manager/blob/800ada85de8d0d8fa0372000380283a3366e74a9/docs/adr/0008-lesson-revision-history.md)
- [docs/adr/0009-typed-lesson-relationships.md](https://github.com/gcomneno/lele-manager/blob/800ada85de8d0d8fa0372000380283a3366e74a9/docs/adr/0009-typed-lesson-relationships.md)
- [docs/adr/0010-knowledge-freshness.md](https://github.com/gcomneno/lele-manager/blob/800ada85de8d0d8fa0372000380283a3366e74a9/docs/adr/0010-knowledge-freshness.md)
- [docs/adr/0011-potential-contradiction-review.md](https://github.com/gcomneno/lele-manager/blob/800ada85de8d0d8fa0372000380283a3366e74a9/docs/adr/0011-potential-contradiction-review.md)

All eight public source artifacts were retrieved from
their identified revisions without authentication
on 2026-12-23.

This establishes public accessibility at the time of
verification, not permanent future availability.

## 7. Methodological extensions

The GEW Agent Role Model introduces a candidate taxonomy
of eight functional roles and an explicit orchestration
boundary.

Existing engineering practices provide antecedents for
individual responsibilities.

The unified taxonomy is classified as EXTENSION.

Its inclusion must not be interpreted as evidence of
an implemented multi-agent orchestration platform.

## 8. Outstanding qualification

The following obligations remain open:

- claim-level semantic source verification;
- review of source authority and applicability;
- publication review of internal methodological sources;
- continued availability of public source references;
- mapping to implemented and manually operated capabilities;
- reproducible engineering case studies;
- independent empirical qualification.

The matrix establishes candidate documentary provenance.

It does not establish independent reproducibility,
comparative superiority, or external methodological acceptance.
