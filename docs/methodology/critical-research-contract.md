# Critical Research Contract (CRC)

Version: 0.1.0-draft  
Status: Candidate methodological extension  
Date: 2026-12-29

## Purpose

Technical correctness, mathematical elegance, scientific value and
practical utility are distinct claims. A passed verification gate
establishes only its declared condition; it does not establish that
a project deserves further investment.

Researchers and agents should actively challenge hypotheses, identify
counterexamples, investigate existing alternatives, and recommend
stopping when evidence does not justify continuation. Enthusiasm,
agreement, prior expenditure and formal sophistication are not evidence
of value.

## Research admission

Before authorizing a substantive research mission, answer all six
questions. A short mission record is sufficient; do not create a
separate document or verification campaign merely to satisfy the CRC.

| Gate | Required question | Minimum evidence or commitment |
| --- | --- | --- |
| CRC-G1 — Purpose | What concrete problem are we solving? | A specific problem or scientific question, intended beneficiary or knowledge gain, and measurable outcome. |
| CRC-G2 — Baseline | Who already solves it, and with what results? | Relevant existing methods, a fair comparator and known limitations; identify missing evidence explicitly. |
| CRC-G3 — Advantage | Why might our approach be better? | A falsifiable, plausible advantage on a stated metric under comparable conditions, including overhead and trade-offs. |
| CRC-G4 — Falsification | What is the cheapest experiment that could prove us wrong? | A bounded counterexample, analytical check or comparative test with a predefined criterion. |
| CRC-G5 — Stop | Which result will require us to abandon or suspend the approach? | A predefined negative threshold, a decision on inconclusive results and explicit conditions for reconsideration. |
| CRC-G6 — Budget | How much time, money, compute and agent usage can we spend before obtaining a useful answer? | A finite, proportionate limit and a stop/checkpoint when the limit is reached; no automatic extension. |

A pure exploratory investigation may target a real unresolved scientific
question rather than a commercial use case. It must still state what
knowledge would be gained and how it can be tested economically. A
brief, explicitly bounded reconnaissance may establish the missing
answers; it does not authorize implementation or a wider campaign.

## Decision and sequencing

- **GO (bounded falsification):** the six answers are adequately
  supported and the competent authority approves the proposed scope.
  Execute the least expensive informative test first.
- **GO (substantive development):** preliminary evidence supports the
  declared advantage and justifies further investment within a separately
  justified scope and budget. A technically correct prototype alone is
  insufficient.
- **HOLD:** a prerequisite or useful comparator is missing, evidence is
  inconclusive, or the budget is exhausted. Preserve the checkpoint;
  do not continue by default.
- **NO-GO:** the stop condition is met, or no plausible benefit justifies
  additional investment. Report the reason and preserve useful evidence.

An experimental failure is not an implementation defect by default.
Do not weaken the acceptance threshold, select a more convenient
baseline, redefine the original objective or expand the budget after
observing an unfavorable result to manufacture a success. A genuinely
new objective requires a new admission decision and evidence.

## Responsibilities and reporting

The existing GEW roles remain unchanged. The Supervisor enforces the
admitted scope and budget; the Designer and Reviewer critically test
the assumptions, including the case for not building; the Verifier
checks the specified claims using appropriate independent evidence.
The Human Authority authorizes consequential decisions and any
justified change in budget or scope. The same agent may propose and
criticize an idea, but agreement with itself is not independent
verification.

Report separately:

- hypothesis and original objective;
- observed test outcomes and scope;
- comparative advantage or its absence;
- scientific findings worth retaining;
- practical utility and remaining uncertainty;
- budget used and GO, HOLD or NO-GO decision.

A well-supported negative result is a legitimate scientific outcome,
not a product qualification or a commercial victory. Preserve the
evidence without treating sunk costs as grounds to continue.

## Application and maturity

Apply CRC to new research missions and at the next decision point of
ongoing research before expanding scope or committing further resources.
Do not reopen completed work or rerun qualified experiments solely to
retrofit this contract. The contract is a proposed GEW extension;
no automation, external validation or comparative effectiveness is
claimed.

Related specifications: [engineering lifecycle](engineering-lifecycle.md),
[foundational principles](principles.md), [authority model](authority-model.md),
[verification model](verification-model.md), and
[agent role model](agent-role-model.md).
