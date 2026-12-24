# GiadaWare Engineering Workflow (GEW)

## Governed Agentic Software Engineering

Version: 0.1.0-draft
Status: Candidate methodology
Date: 2026-12-23

## 1. Purpose

GEW formalizes an existing engineering practice developed through
the collaboration between a human maintainer and AI-assisted
software engineering agents.

Its purpose is to make that practice understandable, verifiable,
reproducible, and open to criticism and improvement.

GEW does not claim to introduce an entirely new engineering
discipline. It consolidates existing practices into a coherent
methodological framework.

## 2. Definition

GEW is a specification-driven software engineering methodology,
assisted by AI agents and governed by explicit authority,
operational contracts, independent verification, and controlled
learning.

Artificial intelligence participates in the engineering process
without implicitly acquiring decision-making, epistemic, or
operational authority.

The objective is not to maximize generated code, but to produce
results that are consistent with specifications, verifiable,
and maintainable.

## 3. Objectives

GEW aims to:

- preserve human responsibility for consequential decisions;
- establish authoritative specifications before substantive changes;
- navigate relevant knowledge according to context and authority;
- delegate bounded work to AI agents;
- distinguish facts, assumptions, hypotheses, and evidence;
- verify outcomes independently of agent assertions;
- correct failures without silently expanding authorized scope;
- preserve continuity across sessions, agents, and providers;
- convert qualified experience into reusable knowledge;
- enable external examination, reproduction, and criticism.

## 4. Non-goals

GEW does not aim to:

- replace human engineering responsibility;
- prescribe a particular AI model or provider;
- require a specific agent orchestration engine;
- automate every engineering decision;
- impose a rigid sequential development lifecycle;
- maximize automation regardless of risk or cost;
- treat successful code generation as sufficient verification;
- claim superiority over other methodologies without evidence.

## 5. Methodology and tooling

GEW distinguishes methodological requirements from the tools
used to satisfy them.

The GiadaWare ecosystem currently includes:

- Knowledge Navigation Architecture (KNA);
- Personal Harness;
- Agent Standards and repository-level AGENTS.md contracts;
- GiadaWare AI;
- LeLe Manager.

These components have different responsibilities and maturity
levels. Their inclusion does not imply that they constitute
a fully integrated or automated software platform.

Equivalent tools and procedures may satisfy GEW requirements
provided that the relevant authority, verification, and evidence
boundaries are preserved.

## 6. External methodologies and integration

GEW is open to comparison and selective integration with
existing methodologies, frameworks, and tools.

GitHub Spec Kit, OpenSpec, and Ornith-loop are initial subjects
of comparative investigation.

Their inclusion in this investigation does not establish
compatibility, equivalence, endorsement, or integration.

Integration decisions require explicit scope, evidence,
compatibility assessment, and approval.

## 7. Reference case

Atelier Kit is the initial reference case for examining the
application of GEW practices and KNA.

Its architectural decisions, authority boundaries, operational
contracts, implementation missions, and verification practices
provide material for documenting the methodology.

Documented requirements must remain distinct from implemented
behavior and independently observed verification results.

Projects developed without KNA must not be presented as evidence
of its effectiveness.

## 8. Evidence and maturity

GEW is currently a candidate formalization of an existing
engineering practice.

Individual components may be implemented, manually operated,
experimental, partially implemented, or designed but not yet
implemented.

The methodology must preserve these distinctions.

Comparative effectiveness, reproducibility by independent
practitioners, and compatibility with external orchestration
systems remain subjects of qualification.

## 9. Evolution

GEW evolves through documented experience, explicit review,
independent verification, and approved methodological decisions.

Observed success does not automatically establish a universal
principle.

Unresolved questions remain explicitly unresolved until
sufficient evidence and competent authority support their
resolution.

The methodology itself must remain subject to the engineering
discipline it advocates.
