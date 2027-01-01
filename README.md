# GiadaWare Engineering Workflow (GEW)

**Governed Agentic Software Engineering**

Version: 0.1.0-draft

Status: Candidate methodology

[Italiano](README.it.md)

**How can we make AI-assisted software development disciplined,
controllable, verifiable, and maintainable while avoiding
uncontrolled vibe coding?**

GEW addresses this challenge through an engineering methodology
that integrates AI agents into the software development process
while preserving human accountability, specification quality,
independent verification, and long-term software maintainability.

Start with the [GEW Quick Start](docs/quick-start.md) to try the
method on a small, independent project and compare approaches.

## Why GEW?

AI-assisted software development introduces capabilities
that can accelerate reasoning, implementation, verification,
and knowledge reuse.

Those capabilities do not remove the need for software
engineering.

They make explicit specifications, authority boundaries,
independent verification, and accountable decisions
increasingly important.

GEW formalizes an engineering approach developed through
practical collaboration between human engineers and AI agents.

Its objective is not to maximize generated code, but to
produce specification-consistent, verifiable, maintainable
engineering outcomes.

## What is GEW?

GEW is a specification-driven software engineering methodology
assisted by AI agents and governed by explicit authority,
operational contracts, independent verification, and
controlled learning.

It distinguishes:

- knowledge from authority;
- capability from authorization;
- reasoning autonomy from operational permission;
- implementation from verification;
- verification from acceptance;
- candidate learning from authoritative knowledge.

GEW does not prescribe a particular AI provider, model,
programming language, development environment, or
orchestration engine.

## Foundational principles

| ID | Principle |
| --- | --- |
| GEW-I001 | Capability is not authority. |
| GEW-I002 | AI output is data, never authority. |
| GEW-I003 | Context is not authority. |
| GEW-I004 | Specification precedes substantive implementation. |
| GEW-I005 | Evidence precedes completion claims. |
| GEW-I006 | Verification requires an independent oracle. |
| GEW-I007 | Autonomy does not imply authorization. |
| GEW-I008 | Verified once does not imply universally valid. |
| GEW-I009 | Learning does not imply automatic knowledge promotion. |
| GEW-I010 | Unresolved knowledge remains unresolved. |

See the [foundational principles](docs/methodology/principles.md)
for their rationale and implications.

## Critical Research Contract (CRC)

Before substantive research, establish purpose, baseline, plausible
advantage, inexpensive falsification, stop conditions and budget.
Technical qualification alone does not demonstrate practical value.
A supported negative result may justify stopping, not product success.

See the [Critical Research Contract](docs/methodology/critical-research-contract.md),
a candidate methodological extension.

## Engineering lifecycle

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
```

This is a conceptual lifecycle, not a mandatory waterfall
process or a deployed software architecture.

Activities may be revisited when new evidence invalidates
assumptions or reveals incomplete specifications.

## Functional roles

GEW identifies eight functional responsibilities.

| Role | Responsibility |
| --- | --- |
| Human Authority | Establish authorization and consequential decisions |
| Supervisor | Coordinate bounded engineering activities |
| Knowledge Navigator | Identify applicable authoritative knowledge |
| Designer | Develop specifications and architectural proposals |
| Implementer | Execute authorized changes |
| Reviewer | Identify defects, risks, and inconsistencies |
| Verifier | Evaluate claims against appropriate independent oracles |
| Learning Curator | Prepare and qualify candidate reusable knowledge |

Roles do not necessarily correspond to separate agents
or software processes.

An orchestration mechanism may coordinate these responsibilities
without acquiring implicit decision authority.

See the [Agent Role Model](docs/methodology/agent-role-model.md)
and the [Orchestration Boundary](docs/architecture/orchestration-boundary.md).

## Methodology specification

| Document | Subject |
| --- | --- |
| [Overview](docs/methodology/overview.md) | Scope, objectives, and methodological identity |
| [Principles](docs/methodology/principles.md) | Foundational engineering invariants |
| [Engineering lifecycle](docs/methodology/engineering-lifecycle.md) | Missions, specifications, execution, gates, and closure |
| [Critical Research Contract](docs/methodology/critical-research-contract.md) | Research admission, falsification, stop conditions, and budget |
| [Authority model](docs/methodology/authority-model.md) | Authorization, delegation, autonomy, and escalation |
| [Verification model](docs/methodology/verification-model.md) | Independent oracles, evidence, and correction |
| [Learning model](docs/methodology/learning-model.md) | Qualification and controlled knowledge evolution |
| [Agent role model](docs/methodology/agent-role-model.md) | Functional responsibilities and collaboration |

English is the primary language of the methodology specification.

## The GiadaWare ecosystem

GEW is informed by several existing GiadaWare initiatives.

| Initiative | Contribution |
| --- | --- |
| Knowledge Navigation Architecture (KNA) | Contextual knowledge navigation and authority |
| Personal Harness (PH) | Durable human-agent collaboration protocols |
| Agent Standards | Repository-level engineering governance |
| [GiadaWare AI](https://github.com/gcomneno/giadaware-ai) | Typed advisory AI capabilities and deterministic validation |
| [LeLe Manager](https://github.com/gcomneno/lele-manager) | Canonical lesson management and governed knowledge reuse |

These initiatives have different maturity levels.

Some capabilities are implemented in software.
Others are exercised through interactive collaboration
or remain experimental architectural proposals.

GEW does not claim that these components constitute
an integrated automated platform.

See the [Capability and Maturity Matrix](docs/architecture/capability-maturity-matrix.md).

## Agentic orchestration

GEW separates methodological governance from the mechanism
used to coordinate engineering participants.

Human supervision, interactive agent collaboration,
scripted procedures, and qualified external orchestration
mechanisms are possible realizations.

Ornith-loop is an initial external candidate for investigation.

Potential compatibility and comparative effectiveness
remain unqualified.

No adoption decision has been made.

GEW permits autonomous reasoning within an authorized
mission boundary.

Self-scaffolding does not imply self-authorization.

## Evidence and reproducibility

GEW distinguishes documentary support, behavioral reproduction,
and comparative experimentation.

The initial documentary assessment identifies support
for all ten candidate foundational principles.

Its source inventory contains nineteen artifacts,
eight of which were verified as publicly accessible
without authentication at their identified revisions.

The remaining eleven artifacts are internal.

Complete independent documentary reproduction is therefore
not yet established.

Relevant documents:

- [Principle traceability](docs/governance/principle-traceability.md)
- [Documentary assessment](docs/governance/principle-traceability-review.md)
- [Reproducibility protocol](experiments/reproducibility-protocol.md)

## Reference case: Atelier Kit

The initial reference case reconstructs the engineering
of an isolated public Demo runtime for Atelier Kit.

It examines preventive architectural specification,
bounded authorization, incremental implementation,
verification checkpoints, and operational acceptance.

The case documents historical engineering practices
subsequently formalized within GEW.

It does not establish causal attribution to GEW,
current behavioral correctness, or comparative superiority.

Read the [Atelier Kit reference case](case-studies/atelier-kit/public-demo-runtime-isolation.md).

## Current maturity

| Area | Status |
| --- | --- |
| Methodology specification | Candidate draft |
| Foundational principles | Documentary support identified |
| Unified functional role model | Candidate extension |
| Historical reference case | Documentary reconstruction completed |
| Independent external peer review | Not performed |
| Behavioral reproduction | Not performed |
| Comparative experimentation | Not performed |
| Automated agent orchestration | Not established |
| Integrated automated GEW platform | Not established |

GEW is published for examination, criticism,
reproduction, and further development.

Its claims must remain proportional to their evidence.

## Contributing

Constructive criticism, counterexamples, independent
replications, and alternative engineering approaches
are welcome.

Contributions should distinguish observations,
hypotheses, candidate proposals, and demonstrated results.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The methodology documentation is intended for distribution
under the Creative Commons Attribution 4.0 International
license.

See [LICENSE](LICENSE).

External projects and referenced artifacts retain
their respective licenses.

---

Using AI does not mean abandoning software engineering.

It means reconsidering how to practice it rigorously
in the presence of new capabilities.
