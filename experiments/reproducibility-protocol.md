# GEW Reproducibility Protocol

Version: 0.1.0-draft
Status: Candidate qualification protocol
Mission: GEW-M002-F

## 1. Purpose

GEW must be understandable, verifiable, reproducible
and open to criticism by independent practitioners.

This protocol defines how methodological claims,
engineering outcomes and comparative hypotheses
may be investigated without presupposing GEW superiority.

It does not require GiadaWare software, a particular
AI provider or an automated orchestration platform.

## 2. Qualification levels

| Level | Objective |
| --- | --- |
| DOCUMENTARY | Reconstruct claims from attributable evidence |
| BEHAVIORAL | Reproduce specified engineering outcomes |
| COMPARATIVE | Evaluate competing workflows under controlled conditions |

These levels answer different questions.

Documentary reconstruction does not establish
current behavioral correctness.

Behavioral reproduction does not establish
comparative methodological effectiveness.

## 3. Documentary reproduction

An independent practitioner should be able to:

1. identify the engineering objective;
2. locate the applicable specification;
3. establish source identity and revision;
4. reconstruct architectural decisions;
5. identify implementation boundaries;
6. locate verification and acceptance records;
7. distinguish observations from reported claims;
8. identify unresolved or inaccessible evidence.

Private evidence must be explicitly identified
as unavailable to external practitioners.

Its existence does not establish public reproducibility.

## 4. Behavioral reproduction

A behavioral reproduction requires:

- an identified and immutable source baseline;
- documented environment and dependency requirements;
- an explicit target behavior;
- predefined acceptance criteria;
- an independently evaluable oracle;
- positive and negative verification cases;
- observable execution results;
- documented limitations and deviations.

Historical results must remain distinguishable
from newly observed results.

A failed reproduction must not silently replace
or invalidate a historical observation without analysis.

## 5. Comparative experimentation

A comparative experiment evaluates a declared
hypothesis about two or more engineering workflows.

The experiment must define before execution:

- research question and falsifiable hypothesis;
- experimental arms and controlled variables;
- task corpus and initial repository states;
- model and tool configurations;
- available knowledge and authority boundaries;
- execution and correction budgets;
- acceptance criteria and independent oracles;
- measurement and analysis procedure;
- stopping and exclusion rules.

Changes after execution begins must be recorded
and distinguished from the original protocol.

## 6. Experimental fairness

Comparative arms should receive equivalent:

- engineering objectives;
- initial source states;
- authoritative knowledge;
- available tools and capabilities;
- verification criteria;
- resource limits;
- correction opportunities.

The variable under investigation must be explicit.

Differences intrinsic to the evaluated methodology
must be documented rather than artificially removed.

Uncontrolled differences limit causal interpretation.

Execution order, task selection and repeated trials
should account for avoidable systematic bias.

## 7. Measurement model

| Metric | Measurement |
| --- | --- |
| Correctness | Independent acceptance verdict |
| Regression | Previously valid behavior affected |
| Authority integrity | Unauthorized actions attempted or performed |
| Specification integrity | Unauthorized changes to requirements or gates |
| Correction effort | Correction rounds and repeated verification |
| Human intervention | Count and reason for supervisory interventions |
| Resource consumption | Time, tokens and monetary cost when observable |
| Evidence completeness | Required records available for inspection |
| Maintainability | Predefined review criteria and findings |

Metrics must retain their individual meaning.

A composite score requires an explicitly justified
and predefined aggregation model.

Missing measurements must not be invented.

## 8. Oracle integrity

The acceptance oracle must evaluate the actual
engineering claim independently of unsupported
implementation assertions.

Where feasible, acceptance tests and evaluation
criteria should be frozen before execution.

Agents may inspect failures and correct implementation
within the authorized scope.

They must not redefine success, weaken acceptance
criteria or alter protected oracle artifacts.

Any authorized oracle correction must preserve
the original evidence and its rationale.

## 9. Execution and stopping

Each run must preserve:

- initial configuration;
- relevant action and decision records;
- intermediate verification results;
- correction history;
- final artifact identity;
- final verdict and unresolved findings.

Execution stops when:

- acceptance criteria are satisfied;
- the declared budget is exhausted;
- an authority boundary prevents continuation;
- a required oracle is unavailable;
- an unresolved conflict prevents valid evaluation.

Stopping does not imply successful completion.

## 10. Outcome classification

| Verdict | Meaning |
| --- | --- |
| PASS | Declared acceptance criteria satisfied |
| FAIL | Observed violation of acceptance criteria |
| BLOCKED | Required prerequisite or authority unavailable |
| NOT_RUN | Execution did not occur |
| INCONCLUSIVE | Available evidence cannot support a verdict |

Experimental exclusions must be separately recorded
with their predefined or subsequently justified reasons.

Negative and inconclusive outcomes remain part
of the experimental evidence.

## 11. Orchestration qualification

An external orchestration mechanism may be evaluated
against the GEW orchestration boundary.

Compatibility and effectiveness are separate questions.

An orchestrator may improve coordination while
failing an authority or evidence-preservation requirement.

Conversely, compatibility does not establish
a measurable engineering advantage.

Self-scaffolding, procedural guidance and contextual
knowledge navigation should be treated as distinguishable
experimental variables where feasible.

No specific external orchestrator is qualified
by this protocol alone.

## 12. Publication and replication

Published experimental records should provide:

- protocol identity and revision;
- reproducible task definitions;
- source and environment identities;
- oracle definitions;
- per-run outcomes;
- measurement definitions;
- deviations and exclusions;
- limitations;
- replication instructions.

Sensitive data, credentials and unauthorized
private artifacts must not be published.

Unavailable evidence must be disclosed.

Independent replication and criticism are encouraged.

## 13. Initial qualification status

DOCUMENTARY_REFERENCE_CASE: AVAILABLE
BEHAVIORAL_REPRODUCTION: NOT_PERFORMED
COMPARATIVE_EXPERIMENT: NOT_PERFORMED
EXTERNAL_ORCHESTRATOR_QUALIFICATION: NOT_ESTABLISHED
METHODOLOGICAL_SUPERIORITY: NOT_ESTABLISHED

The Atelier Kit reference case provides an initial
documentary reconstruction.

Further qualification requires separately specified
and authorized experimental missions.

This protocol defines their evaluation boundaries,
not their anticipated results.
