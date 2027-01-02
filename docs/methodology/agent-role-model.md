# GEW Agent Role Model

Version: 0.1.0-draft
Status: Candidate methodological extension
Date: 2026-12-23

## 1. Purpose

The GEW agent role model defines the responsibilities,
authority boundaries, obligations, and interactions of
participants in governed agentic software engineering.

It separates methodological governance from the mechanisms
used to instantiate, coordinate, and execute agent activities.

The model does not prescribe a particular orchestration engine,
AI provider, agent framework, or deployment architecture.

## 2. Fundamental distinctions

| Concept | Meaning |
| --- | --- |
| Role | A defined set of responsibilities and obligations. |
| Participant | A human, agent, or software component performing a function. |
| Agent | A computational participant capable of delegated reasoning or action. |
| Task mode | The category of engineering activity being performed. |
| Capability | The ability to perform a particular operation. |
| Mandate | The authorized scope assigned to a participant. |
| Orchestrator | A mechanism coordinating participants and activities. |
| Oracle | A mechanism or assessment procedure evaluating a criterion. |

A role is not an agent instance.

A task mode is not a role.

A capability is not authorization.

An orchestrator is not inherently an authority.

An oracle is not necessarily an agent.

## 3. Governance relationship

All participants remain subject to the applicable GEW
principles, contracts, specifications, and authority boundaries.

GEW defines methodological responsibilities.

An orchestration mechanism may implement their coordination.

Neither agent instantiation nor role assignment independently
establishes authorization.

The governance relationship is conceptual and does not
require a particular software process hierarchy.

## 4. Reference roles

GEW proposes the following functional roles.

| Identifier | Role | Primary responsibility |
| --- | --- | --- |
| GEW-R001 | Human Authority | Govern consequential decisions and delegation. |
| GEW-R002 | Supervisor | Maintain mission coherence and coordinate escalation. |
| GEW-R003 | Knowledge Navigator | Resolve relevant sources, context, and provenance. |
| GEW-R004 | Designer | Produce bounded specifications and design proposals. |
| GEW-R005 | Implementer | Execute authorized engineering changes. |
| GEW-R006 | Reviewer | Examine artifacts, decisions, assumptions, and risks. |
| GEW-R007 | Verifier | Evaluate declared conditions through appropriate oracles. |
| GEW-R008 | Learning Curator | Prepare and qualify candidate reusable knowledge. |

These roles represent functional responsibilities rather
than mandatory separate agent instances.

The Human Authority role must be occupied by a competent
human participant or human governance body.

Other roles may be performed by humans, AI agents, software
components, or combinations of these participants.

The taxonomy is a candidate extension and does not establish
that every role is currently implemented as software.

## 5. Role contracts

Each assigned role should have an applicable contract
defining, where relevant:

- role identifier and responsibilities;
- authorized mission and scope;
- required authoritative inputs;
- permitted capabilities and operations;
- prohibited operations;
- expected outputs and evidence;
- applicable verification obligations;
- dependencies and handoff conditions;
- escalation and stop conditions;
- completion criteria.

Role contracts must remain consistent with governing
specifications and authority boundaries.

A role assignment must not silently expand an existing mandate.

## 6. Human Authority and Supervisor

The Human Authority governs consequential decisions
within its legitimate competence.

Its responsibilities include establishing mandates,
resolving consequential conflicts, approving material
scope changes, and accepting engineering outcomes.

The Supervisor maintains coherence across delegated
activities, checkpoints, verification obligations,
and unresolved conditions.

The Supervisor may coordinate work and recommend decisions.

An AI Supervisor does not inherit human authority merely
because it supervises other agents.

Routine coordination may be delegated without transferring
responsibility for consequential decisions.

## 7. Knowledge Navigator and Designer

The Knowledge Navigator identifies relevant authoritative
sources, contextual applicability, provenance, and conflicts.

It must distinguish available information from authoritative
knowledge and observed behavior from intended behavior.

The Designer translates authorized objectives and applicable
knowledge into bounded engineering proposals.

Design outputs should identify assumptions, constraints,
affected boundaries, and acceptance criteria.

Neither role independently accepts consequential architectural
changes or promotes unresolved assumptions into canonical facts.

## 8. Implementer

The Implementer executes authorized engineering changes
according to applicable specifications and contracts.

It may exercise reasoning and execution autonomy within
its assigned mandate.

The Implementer must not independently accept implementation
choices. Unresolved design and implementation decisions must be
presented with their alternatives, constraints, and consequences
for explicit human approval before implementation.

Previously approved decisions and bounded decision rules may
be executed without repetitive authorization.

The Implementer may report verification outcomes and recommend
strategic decisions, but must not assume human GO/NO_GO authority.

Its responsibilities include:

- preserving accepted invariants;
- protecting unexplained existing state;
- producing observable artifacts and results;
- reporting failures and limitations;
- performing authorized corrections.

The Implementer must not silently redefine acceptance
criteria or expand its own operational authority.

## 9. Reviewer

The Reviewer examines engineering artifacts, decisions,
assumptions, and potential risks.

Review may identify defects, contradictions, missing
coverage, architectural deviations, and alternative designs.

Review findings must distinguish demonstrated defects
from hypotheses and recommendations.

An AI review is not inherently an independent oracle.

Reviewer agreement does not independently establish
correctness or semantic acceptance.

## 10. Verifier

The Verifier evaluates declared conditions through
appropriate and operational verification mechanisms.

Its responsibilities include:

- identifying the applicable acceptance criteria;
- establishing oracle relevance and independence;
- verifying prerequisites and artifact identity;
- executing or obtaining observable evaluations;
- preserving negative and inconclusive evidence;
- reporting bounded gate verdicts;
- identifying verification limitations.

The Verifier is governed by GEW in the same manner
as the Implementer.

Its judgment must not depend solely on unsupported
implementation claims.

The Verifier must not alter acceptance criteria merely
to produce a successful verdict.

Verification does not independently confer authority
to accept consequential engineering decisions.

## 11. Learning Curator

The Learning Curator identifies potentially reusable
knowledge arising from engineering experience.

Its responsibilities may include extracting observations,
preparing candidate lessons, detecting duplication,
preserving provenance, and identifying applicability limits.

Candidate lessons, requirements, and procedures remain
distinct from accepted knowledge.

The Learning Curator must not automatically promote
its outputs into authoritative knowledge.

Canonical incorporation requires applicable approval
and persistence verification.

## 12. Role composition and separation

A participant may perform multiple roles when permitted
by the applicable authority and verification requirements.

For example, one agent may navigate knowledge, design
a solution, implement it, and execute deterministic tests.

Role composition must not invalidate required independence
or create an unauthorized conflict of responsibilities.

Distinct agent instances do not automatically establish
independent verification.

Conversely, shared agent identity does not automatically
invalidate an independently evaluated deterministic oracle.

Consequential or high-risk activities may require separate
reviewers, verifiers, execution environments, or approval
authorities.

Such separation requirements must be explicit and
proportional to engineering risk.

## 13. Role interaction

The following diagram illustrates a possible interaction
between functional roles.

It does not prescribe a mandatory agent topology.

```mermaid
flowchart TD
    H[Human Authority] -->|Mandate| S[Supervisor]
    S --> N[Knowledge Navigator]
    N --> D[Designer]
    D --> I[Implementer]
    I --> R[Reviewer]
    I --> V[Verifier]
    O[Independent Oracle] -->|Evaluation evidence| V
    R -->|Findings| S
    V -->|Gate verdicts| S
    S -->|Authorized correction| I
    S -->|Consequential decision| H
    S --> L[Learning Curator]
    L -->|Candidate knowledge| H
```

Applicable GEW contracts govern all participants.

The Supervisor coordinates findings and outcomes without
silently replacing their supporting evidence.

The diagram permits iteration, role composition,
alternative coordination mechanisms, and explicit escalation.

## 14. Orchestration boundary

An orchestration mechanism may provide:

- participant instantiation and role assignment;
- task decomposition and scheduling;
- context and artifact distribution;
- capability and resource restrictions;
- checkpoint management;
- verification coordination;
- bounded corrective feedback loops;
- escalation routing;
- execution and evidence records.

The orchestrator must preserve applicable authority,
authorization, verification, and learning boundaries.

It must not independently:

- expand authorized scope;
- redefine accepted specifications;
- weaken verification criteria;
- conceal failed or incomplete evaluations;
- accept consequential decisions without authority;
- promote candidate knowledge without approval.

GEW may be operated through human coordination,
interactive collaboration, scripted procedures,
or qualified orchestration software.

Automated orchestration is optional.

## 15. Role handoffs and evidence

A handoff should preserve sufficient information for
the receiving participant to perform its responsibilities.

Relevant information may include:

- mission and role identifiers;
- authorized scope;
- applicable source references;
- artifact and revision identities;
- observed results and gate verdicts;
- unresolved assumptions and conflicts;
- remaining obligations;
- applicable stop conditions.

A handoff does not independently establish correctness
or authorize additional operations.

The receiving participant must revalidate mutable
information when necessary.

## 16. External orchestration qualification

Compatibility with an external orchestration engine
must be established through evidence.

Evaluation should examine whether the engine can:

- represent or respect bounded role responsibilities;
- preserve authoritative specifications;
- constrain operational capabilities;
- distinguish review from verification;
- integrate appropriate independent oracles;
- preserve failure and correction evidence;
- enforce or support escalation boundaries;
- preserve explicit acceptance authority;
- prevent unauthorized knowledge promotion.

A successful autonomous implementation is insufficient
to demonstrate complete GEW compatibility.

Ornith-loop is an initial candidate for investigation.

No compatibility, integration, or adoption decision
is established by this specification.

## 17. Related principles and maturity

This specification applies GEW-I001 through GEW-I010.

It complements the engineering lifecycle, authority model,
verification model, and learning model.

The role taxonomy and orchestration boundary constitute
a candidate methodological extension.

Existing interactive engineering practices may provide
evidence for individual role responsibilities.

They do not establish that a dedicated agent orchestration
platform currently exists.

Source traceability, semantic acceptance, implementation
mapping, and external orchestration qualification remain
separate obligations.
