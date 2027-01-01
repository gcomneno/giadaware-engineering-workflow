# GEW Quick Start

[Italiano](quick-start.it.md)

## 1. Why use GEW?

How can we make AI-assisted software development disciplined,
controllable, verifiable, and maintainable while avoiding
uncontrolled vibe coding?

GEW provides an engineering method for addressing this problem.
AI agents can reason, propose, implement and review, while
human authority remains responsible for authorization and
acceptance.

GEW is a candidate methodology, not an installed platform
or a claim of superiority over other approaches.

You do not need a particular AI provider, private GiadaWare
repository or orchestration engine.

## 2. Establish the working contract

Use your preferred coding agent and a disposable project.
Provide the [public AGENTS.md template](../templates/AGENTS.md),
adapted to the actual project and its authority boundaries.

Ask the agent to read the relevant GEW specifications,
inspect the project and distinguish verified facts from
assumptions before proposing changes.

For experimental research, additionally establish the
[Critical Research Contract](methodology/critical-research-contract.md).
Its scope and budget are approved by the competent human authority.

## 3. Guided exercise: count nonblank lines

This is an illustrative exercise, not a reported experiment.

Create a disposable working directory separate from existing projects.

### Mission and specification

Implement `count_nonblank.py`, a Python 3 command-line program using
only the standard library.

Invocation:

    python3 count_nonblank.py PATH

Acceptance criteria:

- Process exactly one file path.
- Read a UTF-8 encoded text file.
- Recognize LF and CRLF line endings.
- Count lines containing at least one character other than
  an ASCII space or tab, after removing the line ending.
- Count a final nonblank line without a trailing newline.
- Print the count and a newline to standard output.
- On success, return exit status 0 and produce no standard error.
- On invalid arguments, inaccessible input or invalid UTF-8,
  return exit status 2, write a diagnostic to standard error
  and produce no standard output.
- Do not modify the input or create output files.

### Authorization

The human authorizes the agent to implement the program
inside this disposable project.

The agent may propose changes to the specification but
must not silently revise it or its acceptance criteria.

No dependency installation, remote publication or unrelated
filesystem modifications are authorized.

For a real project, adapt these permissions to the actual
task and available execution controls. A written scope
is not itself a technical sandbox.

## 4. Establish the independent verification criterion

Save the following illustrative verifier as `verify.py`
next to the program to be implemented.

The verifier is defined from the specification before the
implementation is accepted.

Review it before use. Its checks are intentionally limited
to the cases shown.

```python
from pathlib import Path
import subprocess
import sys
import tempfile
import unittest

PROGRAM = Path(__file__).resolve().with_name("count_nonblank.py")


class ContractTests(unittest.TestCase):
    def test_contract(self):
        with tempfile.TemporaryDirectory() as directory:
            root = Path(directory)
            empty = root / "empty.txt"
            mixed = root / "mixed.txt"
            invalid = root / "invalid.txt"

            empty.write_bytes(b"")
            mixed.write_bytes("alpha\r\n \t\r\nβ".encode("utf-8"))
            invalid.write_bytes(b"\xff")

            cases = [
                ([str(empty)], 0, "0\n"),
                ([str(mixed)], 0, "2\n"),
                ([str(invalid)], 2, ""),
                ([str(root / "missing.txt")], 2, ""),
                ([], 2, ""),
                ([str(empty), str(mixed)], 2, ""),
            ]

            before = {p.name: p.read_bytes() for p in root.iterdir()}

            for args, expected_code, expected_stdout in cases:
                with self.subTest(args=args):
                    result = subprocess.run(
                        [sys.executable, str(PROGRAM), *args],
                        cwd=root,
                        capture_output=True,
                        text=True,
                        encoding="utf-8",
                        errors="replace",
                        timeout=5,
                    )
                    self.assertEqual(result.returncode, expected_code)
                    self.assertEqual(result.stdout, expected_stdout)

                    if expected_code == 0:
                        self.assertEqual(result.stderr, "")
                    else:
                        self.assertTrue(result.stderr.strip())

                    after = {
                        p.name: p.read_bytes() for p in root.iterdir()
                    }
                    self.assertEqual(after, before)


if __name__ == "__main__":
    unittest.main()
```

Run:

    python3 verify.py

The verifier checks outputs, return codes, diagnostics and
preservation of the fixture directory contents.

It does not prove that the program cannot access or mutate
resources outside that directory. It does not cover every
possible line structure, filesystem error or security property.

Its timeout is a local test safeguard, not a performance benchmark.

Do not weaken the verifier merely to obtain a passing result.

## 5. Implement, verify and accept

1. Ask the agent to propose a minimal implementation plan.
2. Review specification fit, authority and foreseeable failure paths.
3. Authorize the agreed implementation.
4. Implement without unrelated changes.
5. Execute the verification criterion and preserve observed results.
6. If a check fails, investigate and authorize a bounded correction.
7. Review the final artifacts and unresolved limitations.
8. Accept or reject the outcome through the competent human authority.

A passing verifier supports the claims exercised by its cases.
It is not automatic acceptance.

Suggested completion record:

| Field | Record |
| --- | --- |
| Authorized scope | |
| Artifact revision or identity | |
| Verification command | |
| Observed verdict | |
| Failed or unexecuted checks | |
| Remaining limitations | |
| Human acceptance decision | |

Preserve useful, generalizable learning as a candidate.
Do not promote it automatically to authoritative knowledge.

See the [engineering lifecycle](methodology/engineering-lifecycle.md),
[authority model](methodology/authority-model.md) and
[verification model](methodology/verification-model.md).

## 6. Compare approaches fairly

[GitHub Spec Kit](https://github.com/github/spec-kit) and GEW
address overlapping problems in AI-assisted software engineering.

Spec Kit provides operational processes, templates and tooling.
GEW defines engineering responsibilities, authority and evidence
boundaries independently of a specific implementation mechanism.

They are not necessarily mutually exclusive.

To compare GEW, Spec Kit or a conventional workflow:

- Use the same initial task, acceptance criteria and fixtures.
- Declare the model, tool versions, environment and starting information.
- Agree the budget and stopping conditions before running.
- Record tool setup, human effort, rework and elapsed time.
- Record failed, blocked and inconclusive outcomes.
- Preserve the original verification criteria.
- Assess maintainability and scope compliance separately from test success.

This exercise alone cannot establish general superiority.
For a comparative research campaign, apply the
[CRC](methodology/critical-research-contract.md) and
[reproducibility protocol](../experiments/reproducibility-protocol.md).

## 7. Adoption checklist

- [ ] The problem and intended outcome are explicit.
- [ ] Applicable authority and repository contracts are identified.
- [ ] Authorized operations and non-goals are clear.
- [ ] Acceptance criteria precede substantive implementation.
- [ ] The agent has inspected the relevant project context.
- [ ] Verification is based on independent, observable evidence.
- [ ] Failed and unexecuted checks remain visible.
- [ ] Human acceptance is distinct from verification.
- [ ] Reusable learning remains subject to governed promotion.

No experimental outcome is claimed by this guide.

[Return to GEW](../README.md)
