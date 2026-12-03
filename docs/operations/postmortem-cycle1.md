# Cycle 1 Postmortem and Cycle 2 Learning Summary — CampusConnect

## 1. Purpose

This postmortem records what the team learned from the Cycle 1 baseline and how those lessons informed Cycle 2 work. It focuses on evidence visible in the repository: implementation progress, testing, CI behavior, planning accuracy, risk management, architecture decisions, and documentation practices.

This is so that it is easy toidentify process and engineering improvements that make CampusConnect easier to verify, review, and responsibly release.

## 2. Cycle 1 Context

CampusConnect was designed as a student support request and workflow management system. The documented target workflow includes student request submission, request retrieval and status visibility, reviewer access and management, updates and communication, resolution tracking, role-based access, and request history.

The Assignment 5 / Cycle 1 release package established requirements, architecture, risks, planned tests, known limitations, and a release-readiness concern for request submission. The repository's A5 release is named `A5-cycle1-release`.

At the Cycle 1 baseline, important functionality remained planned or unverified. The known-limitations document explicitly recorded request submission as a release-readiness concern and required an executed test with evidence before marking it verified.

## 3. What Went Well

### 3.1 The team established traceable requirements and engineering plans

The repository contains requirement identifiers (REQ-001 through REQ-008), acceptance criteria, task ownership, risk records, architecture documentation, and a requirements-to-test tracker. This created a useful basis for connecting implementation work to expected behavior.

**Evidence:** [Requirements](../requirements/requirements.md), [task plan](../planning/task-plan.md), [risk register](../planning/risk-register.md), [test evidence tracker](../../test-evidence/test-evidence-tracker.md).

### 3.2 The team began using pull requests to record implementation and rationale

The T-01 request form was introduced through PR #62. The PR identifies the related task and requirement, describes files changed, records local manual verification, and points to automated test evidence. Earlier PRs also document improvements to CI, risk management, and architecture review.

**Evidence:** [PR #62 — T-01 Student Request Submission Form](https://github.com/kadeejahi/Kadeeja-Group/pull/62), [PR #41 — CI workflow](https://github.com/kadeejahi/Kadeeja-Group/pull/41), [PR #59 — Architecture review updates](https://github.com/kadeejahi/Kadeeja-Group/pull/59), [PR #60 — Risk register updates](https://github.com/kadeejahi/Kadeeja-Group/pull/60).

### 3.3 The initial form has focused automated tests

Four tests exercise the page load, expected fields, receipt and display of submitted values, and preview-only behavior. The local result file records all four passing.

**Evidence:** [T-01 tests](../../tests/test_student_request_form.py), [recorded test output](../../test-evidence/t01-test-results.txt).

## 4. What Did Not Go as Planned / Problems Identified

### 4.1 Planned scope and implemented scope were not always synchronized

The project requirements and task plan describe a broad workflow, but the current implemented feature slice is T-01: a form that displays a preview. The task plan in the reviewed `main` branch still marks many tasks as Not Started, while PR #62 records T-01 as implemented and tested. This indicates that planning status needs to be reconciled with actual work.

**Impact:** A reviewer can have difficulty determining which requirements are implemented, which tasks are complete, and what is actually included in the release.

**Root-cause assessment:** The available evidence supports a documentation synchronization gap. It does not establish why the updates were missed; the team should confirm whether the cause was ownership, timing, communication, or a deliberate decision to defer task-plan updates.

### 4.2 Early CI success was not sufficient evidence of application correctness

The CI workflow was initially introduced while application code and automated tests were not yet available. The CI evidence records an execution in which the workflow failed at the missing-Python-file safeguard before pytest ran. The team correctly documented that this verified the safeguard, not application behavior.

The workflow was subsequently strengthened to check for a tests directory, collect tests, and execute pytest. Later GitHub Actions runs #35–#40 completed successfully on pull-request activity.

**Impact:** A green workflow can be misunderstood if reviewers do not inspect what actually ran, which commit was tested, and whether tests were discovered and executed.

**Root-cause assessment:** The evidence shows that the original CI signal could be mistaken for application verification when the workflow did not yet have meaningful application tests. The repository does not establish an individual cause or decision behind the initial configuration.

### 4.3 The initial request submission implementation does not complete REQ-001

The T-01 route receives category and description values and displays them in a preview. The source comments explicitly identify the absence of database storage, authentication, and input validation. The automated tests also state that they do not verify those behaviors.

**Impact:** The form demonstrates the interface and request-preview path, but it does not yet create a durable request associated with an authenticated student. The full REQ-001 acceptance criteria are therefore not satisfied.

**Root-cause assessment:** This is consistent with a deliberately limited first implementation slice, not necessarily a defect in the scope of T-01. The release documentation must keep the implementation boundary explicit.

## 5. Cycle 2 Improvements and Their Evidence

| Cycle 2 improvement | Cycle 1 evidence / reason | Evidence observed | Disposition |
|---|---|---|---|
| Implement a first student request submission slice | RR-01 and TEST-01 identified submission as a release-readiness concern | T-01 Flask form, template, styling, PR #62, four passing tests | Implemented as a preview-only slice; full REQ-001 remains Not Verified |
| Improve test evidence quality | TEST-CI-01 showed CI could fail before reaching pytest; broader requirements remained unverified | Updated test evidence tracker, T-01 result file, test cases and execution distinctions | Improved; full system coverage remains incomplete |
| Strengthen CI safeguards | Earlier workflow evidence did not prove tests were discovered or executed | Workflow checks Python files, checks `tests/`, runs pytest collection and tests; later PR workflow runs succeeded | Configured; inspect final commit's run logs before release |
| Improve risk-based release decisions | R-15 lacked sufficient release decision detail | Risk register now includes residual exposure, acceptance authority, evidence, release treatment, follow-up owner, and reconsideration trigger | Documentation improved; acceptance authority and final ownership still require confirmation |
| Improve architectural decision traceability | Architecture review findings required rationale, alternatives, tradeoffs, approval, and evidence | PR #59 updated architecture review; PR #70 adds decision validation but was open at review time | Partially complete; do not count PR #70 until merged and reviewed |
| Improve presentation/evidence organization | Final reviewer needs direct paths to demo and maturity evidence | PRs #68 and #69 organize the final presentation index and demo script; both were open at review time | In progress; confirm merge and final links |

## 6. Key Lessons Learned

1. **A requirement is not complete merely because a screen or route exists.** Completion must be measured against every acceptance criterion, including persistence, identity association, validation, and permissions where required.
2. **A passing test is only evidence for the behavior it actually exercises.** The four T-01 tests are useful, but they do not prove database, authentication, authorization, or end-to-end workflow behavior.
3. **CI must prove that meaningful checks ran.** Reviewers should inspect test discovery, test counts, job logs, commit SHA, and failures rather than relying only on a green status.
4. **Planning artifacts must track implementation continuously.** Task status, requirements traceability, test evidence, and release notes should be updated in the same work cycle as the code change.
5. **A deliberate scope reduction is better than an unsupported completion claim.** Deferred functionality should be identified, assigned where possible, and carried into the known-limitations and risk records.
6. **Architecture and risk decisions need explicit approval and evidence.** Recording a proposed decision is not the same as confirming that the decision remains valid and has been approved.
7. **AI assistance requires human ownership.** The team's policy and verification notes appropriately require contributors to understand AI suggestions, check architectural fit, and log material use.

## 7. Process Changes to Carry Forward

- Keep one authoritative task status and update it when work is merged.
- Link each implementation PR to its requirement, task, tests, and known risks.
- Require test evidence to record the command, date, environment, commit, expected result, actual result, outcome, and supporting artifact.
- Review CI job logs and test discovery output for the exact commit proposed for release.
- Use pull-request checklists as actual review records; complete applicable checks rather than leaving them as boilerplate.
- Assign an owner and follow-up date or milestone to each open risk and deferred requirement.
- Keep planned architecture, proposed decisions, approved decisions, and implemented behavior clearly distinguished.
- Update release notes and known limitations when scope changes or a defect is accepted/deferred.
- Maintain the AI-use log alongside the artifact or activity where AI assistance was incorporated.
