# Atelier Kit: Public Demo Runtime Isolation

Version: 0.1.0-draft
Status: Candidate retrospective reference case
Assessment date: 2026-12-23
Engineering event: 2026-08-12
Mission: GEW-M002-E

## 1. Purpose

This case documents an engineering workflow applied
to a concrete security-sensitive product objective.

It provides historical evidence of practices subsequently
formalized within GEW.

It does not imply that GEW already existed as a formally
named methodology when the engineering work occurred.

## 2. Product objective

Atelier Kit needed a public demonstration of its
authoring workflow without weakening existing
Visitor or private Hosted security boundaries.

The intended journey was:

Public Visitor -> Try Studio -> safe Social edit
-> save -> updated Visitor result.

The objective was demonstrability rather than feature count.

## 3. Source baseline

Repository:

https://github.com/gcomneno/atelier-kit

Inspected revision:

a6b82231736a151d974d4d41e54400a53447442d

Architectural decision:

https://github.com/gcomneno/atelier-kit/blob/a6b82231736a151d974d4d41e54400a53447442d/docs/architecture/adr-0011-public-demo-runtime-isolation.md

Original engineering specification:

https://github.com/gcomneno/atelier-kit/issues/283

The inspected repository was clean.

Uncommitted work from other Atelier Kit workspaces
was excluded from this reference case.

## 4. Preventive specification

Issue #283 records:

- product objective;
- design constraints;
- engineering scope;
- explicit non-scope;
- thirteen acceptance criteria;
- references to existing architectural decisions.

The issue was created at 10:06:17 UTC.

The current issue body alone does not establish
the exact contents of its initial revision.

However, two contemporaneous owner-authored comments,
reported as not edited, provide additional evidence.

At 10:11:12 UTC:

https://github.com/gcomneno/atelier-kit/issues/283#issuecomment-5265322211

The architecture gate established a proposed isolated
deployment topology, guest authority, sandbox repository,
bounded authoring surface and deterministic recovery.

At 10:18:07 UTC:

https://github.com/gcomneno/atelier-kit/issues/283#issuecomment-5265393977

The architecture audit established the separate Demo
runtime decision, authority boundaries, first-slice
constraints and proposed follow-up sequence.

Both records precede the opening of PR #284
at 10:47:06 UTC.

They support preventive architectural specification
relative to the first recorded implementation PR.

They do not establish the exact time at which
local implementation activity began.

## 5. Authority separation

The architecture distinguishes four runtime domains:

| Runtime | Authority |
| --- | --- |
| Visitor | Public read-only presentation |
| Local | Trusted local authoring |
| Hosted | Authenticated and authorized private authoring |
| Demo | Explicitly bounded anonymous guest authoring |

Invalid runtime configurations fail closed.

Demo classification does not itself grant authoring authority.

The public authoring target is isolated from canonical
product and private Hosted repositories.

Repository, branch, writable path, commit message
and credentials remain server-controlled.

The admitted writable document is config/social.yaml.

The sandbox marker remains outside guest writable scope.

Repository verification and mutation are bound
to the same revision through optimistic concurrency.

## 6. Incremental implementation

| PR | Slice | Responsibility | Merge time UTC |
| --- | --- | --- | --- |
| #284 | 1 | Runtime isolation | 10:49:38 |
| #285 | 2 | Guest session and trusted context | 11:10:25 |
| #286 | 3 | Mutation integrity and bounded authority | 11:55:47 |
| #287 | 4 | Sandbox repository and Social adapter | 13:43:50 |
| #288 | 5 | Public composition and recovery | 15:59:02 |

Public implementation records:

- https://github.com/gcomneno/atelier-kit/pull/284
- https://github.com/gcomneno/atelier-kit/pull/285
- https://github.com/gcomneno/atelier-kit/pull/286
- https://github.com/gcomneno/atelier-kit/pull/287
- https://github.com/gcomneno/atelier-kit/pull/288

The implementation sequence progressively admitted
capabilities without granting premature authority.

ADR 0011 evolved alongside the five implementation slices.

The detailed implementation sequence refined the earlier
architectural plan while preserving its principal boundaries.

## 7. Commit identity reconciliation

The inspected local history and GitHub merge metadata
contained different commit identifiers.

All five pairs were available locally and compared
using Git tree-content differences.

| PR | Local commit | GitHub merge commit | Content comparison |
| --- | --- | --- | --- |
| #284 | ffc798e238d30af5e7ac1beca788ddeac7a23bd3 | 2f1be53ce5eeb4e11803398955de14c9e49050b3 | PASS |
| #285 | 1c434e533c9bb63a9a9a503cb517302f5cab3bf4 | 46d2e5044bc6ccad2cd5b37de6d411bf7d897eff | PASS |
| #286 | d793bbc9fd11f31c50d74dbe38741afe5e4331b3 | 387740529cb81d3ac2a9825104c51812b9f96838 | PASS |
| #287 | d46155274278eeaf443d6fd6eb4c3bd7d6e50657 | 7c714b5f13b352c92a560ad8933b715fa929e6d9 | PASS |
| #288 | 18b9bd65e80c7aecf33aef8ce3930f803eb10db1 | a3390f5b4451240a2c2b674db9b120192d6c641b | PASS |

This establishes content equivalence under the
performed comparisons, not commit identity.

The reason for the different commit identifiers
was not established.

## 8. Historical verification

The PR records document focused verification,
regression tests, static checks and boundary audits.

The final implementation PR reports:

| Verification | Historical reported result |
| --- | --- |
| Automated test suite | 819/819 passing |
| Content validation | PASS |
| Static analysis | 0 errors, 0 warnings |
| Production build | PASS |
| Diff integrity | PASS |
| Security-surface audit | PASS |

These are contemporaneous reported results.

The historical test counts are not added together,
because focused and regression suites may overlap.

The test suite was not re-executed during this
retrospective assessment.

GitHub PR review metadata contained no formal reviews.

Independent oracle-based verification must not be
confused with independent human peer review.

## 9. Historical live acceptance

The owner-authored acceptance record was published
at 17:20:53 UTC:

https://github.com/gcomneno/atelier-kit/issues/283#issuecomment-5270098127

It reports the following live observations:

| Operation | Reported observation |
| --- | --- |
| Public Visitor | HTTP 200 and intentional Try Studio CTA |
| Unsupported bootstrap method | HTTP 405 |
| Unauthenticated Social route | HTTP 404 |
| Bootstrap without Origin | HTTP 403 |
| Valid guest bootstrap | HTTP 303 and opaque session cookie |
| Broader Studio access | HTTP 404 |
| Admitted Social mutation | Successful sandbox commit |
| Visitor deployment | Updated Social value visible |
| Operator recovery | Forward reset commit |
| Restored Visitor | Baseline visible |
| Canonical repository | Unchanged throughout mutation/reset |

Historical sandbox mutation:

95a82920f3a291bf1daf3bb2c25d9373b3172120

Historical sandbox reset:

d8b3e4273cd9e6667043510856af601038c2b9a9

The record states that both commits changed only
config/social.yaml.

The reset restored the canonical empty Social baseline.

These observations are historical owner-reported
acceptance evidence, not newly reproduced live results.

No public Demo mutation was performed during
the retrospective assessment.

## 10. Engineering checkpoints

The issue discussion records explicit architectural
decisions, scope boundaries, completed increments,
verification results and next-step decisions.

Examples include:

- runtime isolation before session authority;
- guest-session authority before repository writes;
- mutation integrity before public route composition;
- sandbox verification before repository authority;
- live acceptance after implementation completion.

The issue remained open after the final implementation
merge because operational acceptance was still pending.

The issue was closed at 17:21:14 UTC,
after the historical live acceptance record.

Implementation completion and operational acceptance
were therefore treated as distinct events.

## 11. GEW principle correspondence

| Principle | Case correspondence | Assessment |
| --- | --- | --- |
| GEW-I001 | Runtime classification does not grant authority | ANALOGICAL |
| GEW-I002 | No direct AI-output authority evidence in this case | NOT_ASSESSED |
| GEW-I003 | Context and runtime identity are insufficient for authorization | ANALOGICAL |
| GEW-I004 | Preventive architecture gates and bounded specification | SUPPORTED |
| GEW-I005 | Verification records precede reported closure | SUPPORTED |
| GEW-I006 | Tests and live observations provide oracle-based evidence | DOCUMENTED |
| GEW-I007 | Guest capabilities remain bounded by explicit authorization | ANALOGICAL |
| GEW-I008 | Historical qualification is not current qualification | NOT_ASSESSED |
| GEW-I009 | Governed knowledge promotion was not examined | NOT_ASSESSED |
| GEW-I010 | Pending operational acceptance does not directly establish unresolved knowledge handling | NOT_ASSESSED |

This correspondence is retrospective.

ANALOGICAL identifies a product-level architectural
correspondence rather than direct evidence of
methodological enforcement over engineering agents.

Product security boundaries illustrate relevant GEW
principles but do not independently establish equivalent
enforcement over engineering agents.

The case is not a qualification of every GEW principle.

## 12. Evidence limitations

The reference case does not establish:

- causal attribution of outcomes to GEW;
- superiority over alternative engineering methodologies;
- complete enforcement of every GEW principle;
- exact local implementation start times;
- the initial revision of every historical specification;
- independent external peer review;
- independently reproduced historical test results;
- current production behavior;
- verified completion of every individual acceptance criterion;
- autonomous agent orchestration.

The historical acceptance record reports satisfaction
of the issue acceptance criteria, while Epic #82
reconciliation was described as ongoing.

That remaining administrative activity has not been
independently verified in this assessment.

The elapsed interval between issue creation and closure
was approximately seven hours and fifteen minutes.

It is not a measurement of engineering effort,
agent execution time, cost, or productivity.

## 13. Reference case outcome

DOCUMENTARY_RECONSTRUCTION: COMPLETE
IMPLEMENTATION_SLICES: 5/5
COMMIT_CONTENT_COMPARISONS: 5/5
PREVENTIVE_ARCHITECTURE_RECORDS: RECOVERED
HISTORICAL_AUTOMATED_VERIFICATION: REPORTED
HISTORICAL_LIVE_ACCEPTANCE: REPORTED
INDEPENDENT_PEER_REVIEW: NOT_ESTABLISHED
CURRENT_BEHAVIORAL_REQUALIFICATION: NOT_PERFORMED
COMPARATIVE_EFFECTIVENESS: NOT_ASSESSED
CASE_STATUS: CANDIDATE

This case provides a concrete historical reference
for specification-driven, authority-aware,
incrementally verified engineering.

It motivates further reproducible qualification
without replacing it.
