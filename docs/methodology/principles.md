# GEW Foundational Principles

Version: 0.1.0-draft
Status: Candidate principles
Date: 2026-12-23

## Purpose

These principles define the proposed methodological invariants
of the GiadaWare Engineering Workflow.

They are independent of specific AI providers, programming
languages, development environments, and orchestration engines.

Their identifiers are stable references for specifications,
operational contracts, verification criteria, and case studies.

Their current status is candidate, not normative.

## GEW-I001 — Capability is not authority

The ability to perform an operation does not establish
permission to perform it.

Authority must derive from an applicable and explicitly
recognized source.

Technical access, available tools, and model capabilities
must not be interpreted as implicit authorization.

## GEW-I002 — AI output is data, never authority

AI-generated output constitutes proposed information,
interpretation, or action.

It does not independently establish correctness, permission,
architectural acceptance, or verified completion.

Its use remains subject to applicable validation,
authorization, and engineering judgment.

## GEW-I003 — Context is not authority

Information available to an agent is not necessarily
authoritative for the current task.

Authority depends on the claim, its context, provenance,
applicability, and governing source.

Remembered information must not silently override
current authoritative evidence.

## GEW-I004 — Specification precedes substantive implementation

Substantive implementation requires an adequately defined
intended outcome, scope, constraints, and acceptance criteria.

Specification depth must be proportional to uncertainty,
risk, complexity, and consequences.

Exploration and prototyping remain legitimate activities
when their experimental boundaries are explicit.

This principle does not prescribe a waterfall lifecycle.

## GEW-I005 — Evidence precedes completion claims

Completion must be supported by observable evidence
appropriate to the claimed outcome.

Plans, generated artifacts, agent confidence, and
unexecuted verification procedures do not establish success.

Unverified outcomes must remain explicitly unverified.

## GEW-I006 — Verification requires an independent oracle

Verification must rely on an observable criterion independent
of the unsupported assertion being evaluated.

An oracle may consist of deterministic tests, validators,
compiler results, measured behavior, external evidence,
or explicit human assessment.

Independence concerns the basis of verification and does
not necessarily require a separate agent or tool.

The oracle must be relevant to the actual acceptance claim.

## GEW-I007 — Autonomy does not imply authorization

An agent may exercise reasoning and operational autonomy
within an authorized scope.

Autonomy does not permit the agent to redefine that scope,
change governing constraints, or grant itself additional
authority.

Architectural and implementation choices require prior
explicit approval by the competent human authority.

Approval of an objective is not approval of unspecified
implementation choices.

Routine execution of approved decisions remains permitted
within its established scope.

Technical verification outcomes do not constitute human
acceptance. Strategic GO/NO_GO decisions remain exclusively
with the competent human authority.

## GEW-I008 — Verified once does not imply universally valid

Verification establishes evidence within a defined context,
configuration, scope, and set of assumptions.

Previous success does not establish unconditional validity
under changed circumstances.

Reusable procedures and capabilities require revalidation
when material assumptions change.

## GEW-I009 — Learning does not imply automatic knowledge promotion

Engineering experience may produce observations, evidence,
hypotheses, candidate lessons, and proposed requirements.

These artifacts do not automatically become authoritative
knowledge or accepted engineering rules.

Promotion requires appropriate qualification, review,
approval, and incorporation into the relevant source
of truth.

## GEW-I010 — Unresolved knowledge remains unresolved

Missing evidence, contradictory sources, and unresolved
authority must remain explicitly represented.

Agents must not silently manufacture certainty or select
the interpretation most convenient to task completion.

Work may continue within unaffected and authorized
boundaries, provided the unresolved condition is preserved.

## Application

The principles are intended to operate together.

For example, an autonomous agent may propose an implementation
under an accepted specification, execute authorized operations,
evaluate observable results through an independent oracle,
and propose reusable lessons.

None of these capabilities grants the agent implicit authority
to expand scope, accept its own unsupported completion claims,
or promote its findings into canonical knowledge.

## Qualification

These principles originate from the discovery of existing
GiadaWare engineering practices and operational contracts.

Their source traceability, applicability, limitations, and
relationship to external methodologies will be documented
separately.

Their inclusion in this draft does not establish comparative
effectiveness or independent empirical qualification.
