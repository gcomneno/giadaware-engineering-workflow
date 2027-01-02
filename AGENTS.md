# AGENTS.md

Version: 0.1.0-draft

## 1. Purpose and scope

This document defines repository-level operational
instructions for agents contributing to GEW.

It applies to work within this repository.

It does not impose GEW on external projects or grant
authority over external repositories, services, or systems.

GEW is a candidate software engineering methodology,
not an integrated automated agent platform.

## 2. Orientation

Before substantive changes:

1. Inspect the current branch, working tree, and relevant
   repository state.
2. Read the authorized task and its acceptance criteria.
3. Read README.md and CONTRIBUTING.md.
4. Identify the applicable methodological documents.
5. Establish the affected scope, constraints, and evidence.
6. Identify the smallest coherent change and its verification.

Do not remove, overwrite, reset, or repurpose unexplained
local work.

Use proportionate orientation rather than exhaustive
repository inspection for every minor change.

For research missions, apply the Critical Research Contract before
substantive development or scope expansion. Challenge assumptions and
prefer inexpensive falsification; stop at the agreed budget or stop
condition. Preserve negative results without reframing the objective.

## 3. Authority and precedence

Respect applicable platform, security, and legal constraints.

Within the authorized repository scope, distinguish:

- accepted methodological and architectural decisions;
- verified current repository state;
- authorized task requirements;
- repository operational instructions;
- candidate proposals;
- historical context;
- agent inference.

These categories do not constitute an unconditional
global hierarchy of knowledge sources.

Resolve authority according to the claim, context,
and applicable decision boundaries.

Current repository behavior does not automatically
establish accepted methodological intent.

Investigate material contradictions.

Do not silently choose the interpretation most convenient
for the proposed change.

## 4. Methodological references

Consult the relevant public specifications:

- [Foundational principles](docs/methodology/principles.md)
- [Engineering lifecycle](docs/methodology/engineering-lifecycle.md)
- [Critical Research Contract](docs/methodology/critical-research-contract.md)
- [Authority model](docs/methodology/authority-model.md)
- [Verification model](docs/methodology/verification-model.md)
- [Learning model](docs/methodology/learning-model.md)
- [Agent role model](docs/methodology/agent-role-model.md)
- [Orchestration boundary](docs/architecture/orchestration-boundary.md)

The candidate status of these documents must remain
visible in claims about GEW.

External contributors are not required to access private
GiadaWare sources or install GiadaWare software.

## 5. Task modes

Identify the applicable task mode:

| Mode | Purpose |
| --- | --- |
| EXPLORE | Investigate and establish understanding |
| AUDIT | Examine evidence against defined expectations |
| DESIGN | Develop specifications and candidate decisions |
| IMPLEMENT | Execute authorized changes |
| REVIEW | Assess defects, risks, and inconsistencies |
| VERIFY | Evaluate claims against relevant oracles |
| FORMALIZE | Incorporate accepted decisions into authoritative artifacts |

Exploration, audit, review, and verification do not
implicitly authorize repository modifications.

Design may produce authorized candidate artifacts.

Implementation and formalization require applicable
authorization.

Do not introduce unnecessary mode transitions or routine
approval requests within an already authorized scope.

## 6. Functional responsibilities

Distinguish functional roles from agent instances,
task modes, and software capabilities.

An agent may perform multiple roles when the required
authority and verification boundaries are preserved.

Agents must not acquire implicit human decision authority.

A supervisor or orchestration mechanism may coordinate
authorized activities but must not expand their scope,
weaken acceptance criteria, or conceal failed outcomes.

Independent verification must not depend solely on
unsupported implementation assertions.

## 7. Specification and implementation

Before substantive implementation, establish sufficient
specification, scope, constraints, and acceptance criteria.

Prefer the smallest coherent change that satisfies
the authorized objective.

Preserve unrelated content and existing invariants.

Do not silently change foundational principles,
authority boundaries, verification requirements,
or knowledge-promotion rules.

Present unresolved methodological, architectural, and
implementation choices before treating them as accepted.

Explain alternatives, assumptions, trade-offs, limitations,
and the recommended decision.

Obtain explicit human approval before implementing the
selected choice. Approval of the objective does not imply
approval of unspecified implementation decisions.

Execute previously approved decisions and decision rules
without unnecessary routine approval requests.

When a new unresolved choice emerges, pause the affected
implementation and request a decision.

Do not declare strategic GO/NO_GO, adoption, abandonment,
baseline promotion, or release acceptance on behalf of
the human authority.

Report technical PASS/FAIL and recommend strategic decisions
separately. Mandatory execution stops remain enforceable.

Reasoning autonomy is permitted within authorized
boundaries.

Autonomy does not imply authorization.

## 8. Verification and correction

Verify the actual claim using an appropriate independent
oracle.

For documentation changes, applicable checks may include:

- reference and link integrity;
- identifier consistency;
- structural validation;
- diagram syntax and rendering;
- semantic consistency;
- bilingual equivalence;
- source provenance;
- publication-boundary integrity.

Structural validation does not establish semantic validity.

Preserve relevant failure evidence.

Investigate failures, perform authorized bounded corrections,
and repeat the relevant verification.

Do not weaken acceptance criteria to manufacture success.

Distinguish PASS, FAIL, BLOCKED, NOT_RUN, and INCONCLUSIVE.

Do not claim that a check passed unless its result
was actually observed.

## 9. Evidence and methodological maturity

Distinguish observations, documentary evidence, hypotheses,
candidate proposals, and demonstrated results.

Preserve the distinction between:

- documentary support;
- behavioral reproduction;
- comparative effectiveness;
- methodological acceptance;
- software implementation maturity.

Consult the
[Capability and Maturity Matrix](docs/architecture/capability-maturity-matrix.md)
before making implementation claims.

Use the
[Reproducibility Protocol](experiments/reproducibility-protocol.md)
for experimental contributions.

Do not present historical case studies as proof of
causal attribution or comparative superiority.

## 10. Publication and privacy boundaries

This repository is intended for public distribution.

Do not introduce secrets, credentials, personal information,
private source contents, or restricted evidence.

The internal source registry is excluded from publication.

Do not force-add ignored internal artifacts.

Review the exact publication inventory before committing
or publishing content.

Public descriptions of internal methodological sources
must not imply that those sources are externally accessible.

Preserve third-party attribution and licensing boundaries.

## 11. Repository operations

Inspect relevant changes and repository status before
declaring work complete.

Keep unrelated changes outside the authorized contribution.

Do not commit, push, publish releases, modify remote
settings, or perform destructive repository operations
without applicable authorization.

Authorization for local editing does not independently
authorize remote publication.

When using gh pr view with --repo, provide an explicit
pull request number, URL, or branch argument.

Distinguish local changes, Git incorporation, remote
publication, and semantic acceptance.

## 12. Governed learning

Record reusable lessons as candidates supported by
appropriate evidence.

Distinguish contextual observations from generalizable
knowledge.

Do not automatically promote lessons, requirements,
or procedures into authoritative knowledge.

At verified release milestones where applicable governance
requires a retrospective, report QUALIFIED or NONE
and the number of qualified candidate lessons.

Do not fabricate lessons to satisfy a procedural requirement.

Do not modify external knowledge stores without
applicable authorization.

## 13. Completion reporting

Report:

- the authorized objective;
- material changes;
- observed verification results;
- unresolved limitations and blockers;
- consequential decisions requiring acceptance;
- repository and publication state.

Use concise reporting proportional to the task.

Partial success must remain distinguishable from
complete success.

Do not treat an unavailable oracle, unresolved conflict,
or exhausted correction budget as a successful outcome.

## 14. Durable repository knowledge

This file is a durable operational entry point.

Update it when accepted repository-level engineering
requirements materially change.

Do not use it as a session transcript, temporary task
list, or substitute for focused methodological contracts.

Proposed changes to this file remain subject to review
and acceptance.

The repository should practice the engineering discipline
that GEW proposes.
