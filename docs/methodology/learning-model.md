# GEW Learning Model

Version: 0.1.0-draft
Status: Candidate specification
Date: 2026-12-23

## 1. Purpose

The GEW learning model defines how engineering experience
may contribute to reusable and authoritative knowledge.

Its purpose is to preserve useful discoveries, prevent
repeated mistakes, improve engineering practices, and
maintain continuity across projects, agents, and sessions.

Learning must remain governed by evidence, contextual
applicability, explicit authority, and controlled promotion.

## 2. Fundamental distinctions

GEW distinguishes the following knowledge artifacts.

| Artifact | Meaning |
| --- | --- |
| Observation | A recorded occurrence or result. |
| Evidence | An observation relevant to a specific claim. |
| Hypothesis | A proposed explanation requiring evaluation. |
| Candidate lesson | A potentially reusable insight derived from experience. |
| Candidate requirement | A proposed engineering obligation. |
| Candidate procedure | A potentially reusable sequence of operations. |
| Accepted knowledge | Knowledge approved within a defined authority and scope. |
| Formalized knowledge | Accepted knowledge incorporated into its authoritative destination. |

These artifacts have different epistemic and operational roles.

Their existence does not imply correctness, approval,
general applicability, or authority.

## 3. Sources of learning

Learning may originate from:

- successful engineering activities;
- implementation failures;
- verification failures;
- architectural decisions;
- unexpected runtime behavior;
- security and compatibility findings;
- recurring operational difficulties;
- comparative experiments;
- external research and professional collaboration.

Negative and inconclusive results are legitimate sources
of learning.

Successful execution alone does not establish that the
underlying procedure is generally reusable.

## 4. Reference learning lifecycle

The following diagram describes a candidate learning
process rather than a universal knowledge-state registry.

```mermaid
flowchart TD
    A[Engineering experience] --> B[Observation and evidence]
    B --> C[Candidate knowledge]
    C --> D[Qualification and review]
    D --> E{Authority decision}
    E -->|Accepted| F[Accepted knowledge]
    E -->|Rejected| G[Rejected candidate]
    E -->|Deferred| H[Unresolved candidate]
    F --> I[Canonical incorporation]
    I --> J[Persistence verification]
    J --> K[Contextual reuse]
    K --> L{Material assumptions changed?}
    L -->|Yes| D
    L -->|No| M[Continued applicable use]
```

Not every observation must become a candidate.

Not every candidate must become accepted knowledge.

Not every accepted insight requires a new engineering
contract or architectural abstraction.

## 5. Lesson qualification

A candidate lesson should identify:

- the original engineering problem;
- the relevant context and assumptions;
- the observed outcome;
- supporting evidence;
- the proposed reusable insight;
- applicability and limitations;
- known counterexamples or unresolved questions.

Qualification should distinguish demonstrated facts
from interpretation and generalization.

Lessons should be reviewed for duplication, relevance,
privacy, and actual reuse potential.

Project-specific details should not be generalized
without sufficient justification.

## 6. Requirement evolution

Engineering experience may reveal missing, ambiguous,
or inadequate requirements.

A reference requirement lifecycle distinguishes:

- UNFORMALIZED;
- CANDIDATE;
- ACCEPTED;
- FORMALIZED.

Rejected, unresolved, and superseded requirements
must remain distinguishable where applicable.

Transition from candidate to accepted requires a
decision by the competent authority.

Formalization requires incorporation into the
appropriate authoritative artifact.

A repository commit or merge does not independently
establish semantic acceptance.

Requirement evolution must preserve relevant provenance
and the distinction between evidence and inference.

## 7. Reusable procedures

An observed workflow may become a candidate reusable
procedure.

Qualification should establish:

- intended purpose and scope;
- required prerequisites;
- applicable assumptions;
- authorization boundaries;
- expected inputs and outputs;
- verification criteria;
- known failure and stop conditions;
- supporting execution evidence.

The procedure requires appropriate review and approval
before being treated as an accepted reusable capability.

Agent-created does not mean trusted.

Documented does not mean approved.

Reusable does not mean globally applicable.

Previously successful does not mean currently valid.

Material changes to assumptions require revalidation.

## 8. Architectural retrospectives

A verified release milestone provides an opportunity
to examine the architectural experience accumulated
during engineering work.

Where required by the applicable governance contract,
an architectural retrospective must be performed.

The retrospective should consider:

- consequential architectural decisions;
- alternatives considered;
- supporting evidence;
- unexpected outcomes;
- recurring engineering difficulties;
- potential reusable lessons;
- remaining limitations.

A retrospective may legitimately produce no qualified
lesson.

The retrospective record must explicitly report:

- outcome: QUALIFIED or NONE;
- number of qualified lessons.

QUALIFIED requires at least one qualified lesson.
NONE requires a count of zero.

Qualification does not imply semantic acceptance,
canonical incorporation, or publication.

The process must not manufacture lessons merely to
satisfy a reporting obligation.

Retrospective completion does not automatically
authorize mutation of canonical knowledge.

## 9. Canonical knowledge and persistence

Accepted knowledge should be incorporated into the
authoritative destination appropriate to its scope.

Possible destinations include:

- architectural decision records;
- engineering specifications;
- operational contracts;
- repository-level instructions;
- reusable procedure documentation;
- lesson-learned repositories.

The destination must reflect the responsibility and
authority of the knowledge being formalized.

Unnecessary duplication of authoritative knowledge
should be avoided.

Persistence must be verified before it is reported
as completed.

Derived indexes, summaries, exports, and search
projections must not silently replace their canonical
knowledge sources.

## 10. Knowledge continuity

GEW distinguishes durable knowledge from temporary
working context.

Durable knowledge includes accepted architectural
decisions, requirements, contracts, and qualified lessons.

Temporary context includes session summaries, current
working assumptions, incomplete investigations, and
pending activities.

Session handoffs should preserve sufficient context
for responsible continuation.

Mutable state must be revalidated when necessary.

Remembered information does not override current
authoritative sources.

Continuity must not depend exclusively on a particular
AI model, conversation, or provider.

## 11. External learning

External methodologies, research, tools, and professional
experience may contribute to GEW evolution.

External knowledge should preserve relevant provenance,
applicability, licensing constraints, and limitations.

External claims must remain distinguishable from
independently verified engineering evidence.

Adoption or integration requires evaluation against
applicable requirements and authority boundaries.

GEW must remain open to evidence that contradicts
its current methodological assumptions.

## 12. Freshness, conflict, and revalidation

Accepted knowledge may become outdated, incomplete,
or unsuitable under changed conditions.

Freshness indicators and contradiction detection may
support review without independently establishing truth.

Potential conflicts must remain distinguishable from
demonstrated contradictions.

Review, correction, deprecation, supersession, and
archival require appropriate authority.

Historical evidence should be preserved where relevant.

Revalidation must be proportional to the consequences
of relying on potentially outdated knowledge.

## 13. Agent participation

AI agents may assist with:

- identifying candidate lessons;
- extracting relevant observations;
- proposing generalizations;
- detecting possible duplication;
- identifying potential contradictions;
- proposing requirements and procedures;
- preparing candidate documentation.

These activities do not grant implicit authority
to accept, publish, or promote the resulting knowledge.

Automated knowledge processing must remain distinct
from authoritative knowledge decisions.

The existence of a learning workflow does not establish
that it is automatically implemented or enforced.

## 14. Related principles

This specification primarily applies:

- GEW-I002: AI output is data, never authority.
- GEW-I003: Context is not authority.
- GEW-I005: Evidence precedes completion claims.
- GEW-I008: Verified once does not imply universally valid.
- GEW-I009: Learning does not imply automatic knowledge promotion.
- GEW-I010: Unresolved knowledge remains unresolved.

The learning model complements the engineering lifecycle,
authority model, and verification model.

Its relationship to existing GiadaWare knowledge
architectures, operational contracts, and software
capabilities requires explicit source traceability.

GEW itself remains subject to this learning model.
