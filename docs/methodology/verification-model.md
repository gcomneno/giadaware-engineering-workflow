# GEW Verification Model

Version: 0.1.0-draft
Status: Candidate specification
Date: 2026-12-23

## 1. Purpose

The GEW verification model establishes how engineering claims
are evaluated against observable evidence.

Its purpose is to prevent agent confidence, generated artifacts,
successful execution, and nominal completion from being
mistaken for demonstrated correctness.

Verification must remain proportional to the scope, risk,
complexity, and consequences of the engineering activity.

## 2. Fundamental distinctions

GEW distinguishes the following concepts.

| Concept | Meaning |
| --- | --- |
| Claim | An assertion about an artifact, operation, or outcome. |
| Criterion | A condition against which a claim is evaluated. |
| Observation | A recorded result obtained through examination or execution. |
| Evidence | An observation relevant to evaluating a claim. |
| Oracle | A mechanism or assessment procedure that evaluates a criterion. |
| Gate | A bounded verification decision based on declared criteria. |
| Qualification | Demonstrated suitability within a defined operating envelope. |
| Acceptance | Approval by the competent authority. |

These concepts must not be treated as interchangeable.

Verification evidence may support acceptance without
automatically establishing it.

Acceptance does not manufacture missing verification evidence.

## 3. Acceptance criteria

Acceptance criteria should be established before substantive
implementation or derived from applicable accepted specifications.

Criteria must describe the intended outcome rather than
merely the successful execution of an implementation procedure.

For consequential work, criteria should identify:

- required behavior;
- preserved invariants;
- relevant negative conditions;
- applicable operating assumptions;
- required verification evidence;
- conditions preventing acceptance.

Criteria may be revised when justified by new evidence.

Such revisions require appropriate authority and must preserve
the distinction between the original and revised criteria.

Criteria must not be weakened merely to obtain a passing verdict.

## 4. Independent oracles

An oracle must evaluate the relevant claim independently
of the unsupported assertion being examined.

Suitable oracles may include:

- deterministic automated tests;
- compilers and static analysis;
- schema and contract validators;
- observed runtime behavior;
- reproducible measurements;
- integrity checks;
- independently obtained external evidence;
- explicit human assessment against declared criteria.

A separate agent is not inherently an independent oracle.

Conversely, an agent may execute a deterministic oracle
against its own implementation without invalidating the
oracle's independence.

Independence depends on the basis of evaluation, not merely
on the identity of the executor.

An oracle must be relevant to the actual acceptance claim.

## 5. Verification of the verification mechanism

A passing oracle is useful only when its evaluation
mechanism is itself appropriate and operational.

Where relevant, verification must establish that:

- the intended checks were actually executed;
- the correct artifact or revision was evaluated;
- required fixtures and prerequisites were available;
- the environment matched applicable assumptions;
- expected negative conditions were exercised;
- failures were not silently suppressed;
- skipped or incomplete checks remain visible.

A successful process exit does not necessarily establish
that meaningful verification occurred.

A test suite reporting success without executing its intended
tests does not establish behavioral correctness.

A checksum establishes artifact identity or integrity relative
to a trusted reference, not semantic correctness.

## 6. Gate semantics

A gate evaluates a bounded condition.

The reference gate verdicts are:

| Verdict | Meaning |
| --- | --- |
| PASS | Available evidence demonstrates the declared condition. |
| FAIL | Observed evidence contradicts the declared condition. |
| BLOCKED | A necessary prerequisite prevents evaluation. |
| NOT_RUN | The required evaluation has not been executed. |
| INCONCLUSIVE | Evaluation occurred, but the evidence is insufficient. |

Each gate should identify its criterion, evidence, and verdict.

Gate verdicts must remain limited to their declared scope.

A structural verification gate must not be represented as
semantic approval.

A passing local gate must not be represented as remote,
deployment, or production verification.

Aggregate verdicts must preserve failed, blocked, skipped,
and inconclusive constituent checks.

## 7. Corrective feedback loop

GEW adopts the following reference feedback cycle.

```mermaid
flowchart TD
    A[Authorized agent action] --> B[Observable result]
    B --> C[Independent oracle]
    C --> D{Gate verdict}
    D -->|PASS| E[Verified condition]
    D -->|FAIL| F[Preserve failure evidence]
    F --> G[Investigate cause]
    G --> H{Correction authorized and feasible?}
    H -->|Yes| I[Bounded correction]
    I --> B
    H -->|No| J[Stop or escalate]
    D -->|Other verdict| K[Qualify or resolve prerequisite]
```

The correction loop should:

1. Preserve the observed failure.
2. Investigate the smallest plausible cause.
3. Identify an authorized corrective action.
4. Apply the smallest coherent correction.
5. Repeat the relevant verification.
6. Evaluate whether broader regression checks are required.

The loop must remain bounded by authorization, resources,
risk, and applicable stop conditions.

Repeated failure does not authorize arbitrary scope expansion.

## 8. Verification strategy

Verification should progress from focused checks toward
broader checks when justified by the affected boundaries.

Depending on the activity, this may include:

- focused behavioral tests;
- negative and boundary-condition tests;
- regression suites;
- static analysis and type checking;
- integration and compatibility checks;
- security and concurrency verification;
- build and packaging verification;
- runtime and deployment qualification.

The strategy must reflect the actual engineering risk.

GEW does not require every verification mechanism for
every change.

Omitted checks must not be represented as executed.

## 9. Evidence provenance

Verification evidence should preserve sufficient context
to support interpretation and, where feasible, reproduction.

Relevant information may include:

- mission and gate identifiers;
- artifact and revision identities;
- verification procedure;
- oracle identity and version;
- environment and configuration;
- observed results;
- execution status;
- material assumptions;
- known limitations;
- observation time.

Evidence collection must respect privacy, security,
confidentiality, and authorized publication boundaries.

Credentials, private data, and unnecessary sensitive
information must not be included in public evidence.

Historical evidence must not silently substitute for
current verification when relevant conditions have changed.

## 10. AI-assisted review

AI reviewers may contribute to verification by identifying:

- inconsistencies with specifications;
- missing test coverage;
- plausible defects;
- architectural deviations;
- unexamined assumptions;
- potential security or compatibility risks.

AI-generated assessments remain subject to GEW-I002.

Agreement between multiple AI agents does not independently
establish correctness.

Reviewer findings should be evaluated against relevant
evidence and applicable criteria.

Where qualitative judgment is necessary, the review basis,
limitations, and responsible acceptance authority should
remain explicit.

AI review must not replace an available and appropriate
deterministic oracle merely for convenience.

## 11. Qualification and reproducibility

Qualification establishes suitability within an explicitly
defined operating envelope.

The envelope may include:

- artifact or capability identity;
- implementation and dependency versions;
- execution environment;
- configuration and inputs;
- expected behavior;
- evaluation criteria;
- known exclusions and limitations.

For nondeterministic systems, qualification may require
repeated observations and an explicit evaluation protocol.

A single successful execution must not be generalized
into unconditional suitability.

Comparative experiments should use equivalent acceptance
criteria, controlled variables, declared resource budgets,
and reproducible evaluation procedures.

Negative and inconclusive results must remain available
for interpretation.

## 12. Completion and acceptance

Engineering closure must distinguish:

- artifacts produced;
- checks executed;
- conditions demonstrated;
- failures and unresolved limitations;
- qualification achieved;
- semantic acceptance;
- persistence and publication status.

A successful verification result supports only the claim
that was actually evaluated.

Partial success must be preserved when independently
supported.

Where required evidence is unavailable, the corresponding
completion claim must remain blocked or qualified.

Human acceptance must not be represented as empirical
verification unless it includes an appropriate assessment
against the declared criteria.

## 13. Related principles

This specification primarily applies:

- GEW-I002: AI output is data, never authority.
- GEW-I005: Evidence precedes completion claims.
- GEW-I006: Verification requires an independent oracle.
- GEW-I007: Autonomy does not imply authorization.
- GEW-I008: Verified once does not imply universally valid.
- GEW-I010: Unresolved knowledge remains unresolved.

The verification model complements the engineering lifecycle,
authority model, and learning model.

Its relationship to existing GiadaWare operational contracts
and experimental evidence requires explicit source traceability.

The comparative effectiveness of this model remains subject
to independent empirical qualification.
