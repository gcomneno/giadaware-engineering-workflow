# GEW Authority Model

Version: 0.1.0-draft
Status: Candidate specification
Date: 2026-12-23

## 1. Purpose

The GEW authority model defines the boundaries within which
human participants, AI agents, software components, and
engineering artifacts contribute to governed engineering work.

Its purpose is to enable meaningful delegation without
implicitly transferring responsibility or granting unrestricted
authority.

## 2. Fundamental distinctions

GEW distinguishes five concepts.

| Concept | Meaning |
| --- | --- |
| Capability | Ability to perform an operation. |
| Knowledge | Information available for engineering reasoning. |
| Authority | Legitimate competence to govern a claim or decision within a context. |
| Authorization | Permission to perform a bounded operation. |
| Autonomy | Freedom to reason and execute within explicitly approved decisions and decision rules. |

These concepts are related but not interchangeable.

Capability does not establish authorization.

Knowledge availability does not establish epistemic authority.

Autonomy does not permit unilateral scope expansion.

Technical access does not establish legitimate permission.

## 3. Human responsibility

Human participants retain decision authority for engineering
choices within their legitimate competence.

Agents may investigate, compare alternatives, recommend
solutions, and explain their consequences.

Acceptance of architectural and implementation decisions
belongs to the competent human authority. Approval of an
objective does not implicitly approve the means of achieving it.

An implementation choice that establishes or changes an
algorithm, representation, architecture, interface, constraint,
dependency, or engineering trade-off requires prior explicit
human approval.

Approval may establish a bounded decision rule in advance.
Executing that approved rule does not constitute independent
agent decision authority.

Strategic GO/NO_GO decisions, including adoption, continuation,
abandonment, baseline promotion, and release acceptance,
remain exclusively human decisions.

Agents may recommend GO or NO_GO and report the evidence
supporting their recommendation. They must not declare the
human decision independently.

Technical PASS/FAIL results and mandatory execution stops
remain distinct from strategic acceptance or abandonment.

Relevant decisions may include:

- acceptance of architectural changes;
- modification of security boundaries;
- changes to canonical data ownership;
- acceptance of material compatibility risks;
- authorization of irreversible operations;
- publication and deployment;
- acceptance of new methodological requirements.

Human responsibility does not require direct supervision
of every routine operation.

Previously established authorization may govern subsequent
activities within its declared scope.

Human approval cannot override applicable external legal,
security, organizational, or platform constraints.

## 4. Contextual authority

Authority is evaluated in relation to a specific claim,
decision, operation, and context.

A source may be authoritative for one concern without being
authoritative for another.

Examples include:

- an accepted ADR governing architectural intent;
- current implementation establishing observed behavior;
- a specification defining required behavior;
- a repository contract governing contributor operations;
- a test result providing bounded verification evidence;
- an authorized maintainer approving a consequential change.

No source is automatically authoritative for every concern.

Greater specificity, freshness, or proximity does not
independently establish authority.

## 5. Authority resolution

Before relying on a consequential claim or executing a
consequential operation, the agent should determine:

- the relevant context;
- the applicable governing sources;
- the scope of each source's authority;
- the current validity of relevant evidence;
- any material contradictions;
- the authorization required for the intended action.

GEW does not prescribe a universal hierarchy of all knowledge
sources.

Applicable precedence rules may be defined by organizational,
project, repository, or operational contracts.

Current observed behavior must not be confused with accepted
architectural intent.

When these differ, the discrepancy must be preserved and
investigated rather than silently reconciled.

## 6. Delegation

Delegation establishes a bounded operational mandate.

A delegated mission may specify:

- intended outcomes;
- permitted operations;
- affected resources;
- governing constraints;
- verification obligations;
- resource or time limits;
- escalation conditions;
- completion criteria.

An agent may exercise discretion over routine implementation
choices within this mandate.

Delegation does not authorize the agent to redefine its own
mandate or accept consequential deviations on behalf of
the delegating authority.

Delegation may be revised or withdrawn by the competent
authority.

## 7. Agentic autonomy

GEW permits agents to exercise autonomy in:

- selecting relevant reasoning strategies;
- navigating applicable knowledge sources;
- proposing implementation approaches;
- organizing independent activities;
- selecting appropriate verification procedures;
- investigating observed failures;
- performing authorized corrections;
- proposing lessons and improvements.

Such autonomy remains constrained by accepted requirements,
applicable contracts, authorization, and verification criteria.

The agent must not weaken acceptance criteria to obtain
a successful verdict.

The agent must not promote its own unsupported conclusions
into authoritative engineering knowledge.

## 8. Supervision and escalation

Supervision should be proportional to engineering risk,
uncertainty, and consequences.

Routine execution of explicitly approved decisions or
decision rules does not require repetitive human approval.

An unresolved implementation choice must be presented to
the competent human authority before implementation.
Prior approval must not be inferred from silence, historical
practice, technical feasibility, or approval of the objective.

Escalation is required when the intended activity exceeds
existing authorization or when a consequential unresolved
decision prevents justified continuation.

Examples include:

- expansion beyond accepted scope;
- unresolved authority conflicts;
- consequential architectural deviations;
- modification of security or persistence boundaries;
- irreversible or externally visible actions not already authorized;
- inability to establish required verification evidence.

When possible, unaffected and authorized activities may
continue while the unresolved condition is preserved.

## 9. Software enforcement

Authority boundaries may be enforced through technical
mechanisms, operational contracts, human supervision,
or combinations of these mechanisms.

Examples of technical enforcement include:

- access control;
- capability restrictions;
- input validation;
- deterministic admission policies;
- repository protection rules;
- optimistic concurrency controls;
- isolated execution environments.

The existence of a documented rule does not establish
that the rule is technically enforced.

GEW distinguishes documented governance, manually enforced
governance, and implemented enforcement mechanisms.

Claims of enforcement require appropriate evidence.

## 10. External agents and orchestration

External agents, tools, reviewers, and orchestration engines
operate within the authority boundaries applicable to their
assigned responsibilities.

An orchestration engine may coordinate authorized activities
without acquiring authority to change governing requirements.

An AI reviewer may provide useful assessment without becoming
the competent authority for architectural acceptance.

An external tool's successful execution does not independently
establish methodological compliance.

Integration requires explicit assessment of authority,
authorization, evidence, and escalation boundaries.

## 11. Conflict and uncertainty

An unresolved authority conflict must remain explicit.

An agent must not resolve such a conflict merely by choosing
the source that permits easier implementation.

When authorization cannot be established, the affected
operation must not proceed.

When evidence is insufficient, the corresponding claim
must remain qualified or unverified.

Escalation must identify the unresolved condition and the
decision or evidence required to resolve it.

## 12. Related principles

This specification primarily applies:

- GEW-I001: Capability is not authority.
- GEW-I002: AI output is data, never authority.
- GEW-I003: Context is not authority.
- GEW-I007: Autonomy does not imply authorization.
- GEW-I009: Learning does not imply automatic knowledge promotion.
- GEW-I010: Unresolved knowledge remains unresolved.

The authority model is complementary to the engineering
lifecycle, verification model, and learning model.

Its relationship to existing GiadaWare contracts and
implementation mechanisms requires explicit source traceability.
