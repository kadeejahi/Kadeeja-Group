# Assignment 6 — Final Cycle 2 Release Evidence Package

## 1. Project and Repository Information

| Field | Value |
|---|---|
| Project | CampusConnect |
| Team | The Crazy 6 |
| Repository | https://github.com/kadeejahi/Kadeeja-Group |
| Git clone URL | https://github.com/kadeejahi/Kadeeja-Group.git |
| Default branch | `main` |
| Existing release baseline | [`A5-cycle1-release`](https://github.com/kadeejahi/Kadeeja-Group/releases/tag/A5-cycle1-release) |
| Release classification | Limited prototype / demonstration milestone; not production-ready |

## 2. Executive Summary

Cycle 2 added an initial Flask-based student request submission form and four automated tests for the page and preview behavior. The repository also improved its CI workflow, test evidence tracking, risk decision documentation, and architectural review records.

The implementation currently demonstrates a student-facing form and a preview of entered request information. It does not yet persist requests, authenticate users, validate required fields, or implement the full student/reviewer request workflow. The evidence package therefore supports a limited prototype claim, not a production-readiness claim or completion of all REQ-001 through REQ-008 requirements.

## 3. Primary Assignment 6 Deliverables

| Deliverable | Repository location | Status / notes |
|---|---|---|
| Final release notes | [Final release notes](final-release-notes.md) | Created for Cycle 2; final release approval pending. |
| Postmortem / Cycle 2 learning summary | [Postmortem](../operations/postmortem-cycle1.md) | Created for Cycle 2; documents lessons learned and improvements. |
| Assignment 6 final evidence README | [Final evidence package](assignment6-final-release-package.md) | This file. |
| Final release baseline | [GitHub Releases](https://github.com/kadeejahi/Kadeeja-Group/releases) | Final A6 release tag and commit pending confirmation. |
| Changed files since A5 | [Changed-file summary](changed-files-since-a5.md) | Created for A6; pending merge. |
| Cycle 2 re-estimation / maturity backlog | [Re-estimation](../planning/Re%20Estimates.md), [Task plan](../planning/task-plan.md), [Maturity index](cycle2-maturity-index.md) | Cycle 2 planning and maturity documentation; final integration pending. |
| Final testing and validation evidence | [Test evidence tracker](../../test-evidence/test-evidence-tracker.md), [T-01 test results](../../test-evidence/t01-test-results.txt), [Automated tests](../../tests/test_student_request_form.py), [Test cases](../testing/test-cases.md) | Four T-01 tests passed; full-system testing remains incomplete. |
| CI/CD final evidence | [CI evidence](../testing/ci-evidence.md), [CI workflow](../../.github/workflows/ci.yml), [GitHub Actions](https://github.com/kadeejahi/Kadeeja-Group/actions) | Updated Cycle 2 CI/CD evidence; four automated tests passed. Final baseline verification pending. |
| Final defect review | [Defect review](../quality/defect-review.md), [Defect log](../quality/defect-log.md) | Defect log updated; final defect dispositions require confirmation. |
| Final risk register / residual risks | [Risk register](../planning/risk-register.md), [Known limitations](known-limitations.md) | Updated residual risk documentation, mitigation effectiveness, and release limitations. Final risk acceptance pending. |
| Observability evidence | [Observability plan](../observability/observability-plan.md), [Runtime evidence](../observability/runtime-evidence.md), [Metrics notes](../observability/metrics-notes.md) | Existing artifacts; final runtime evidence requires verification. |
| Runbook / operational readiness | [Runbook](../operations/runbook.md) | Updated setup instructions, troubleshooting, recovery procedures, and operational limitations reported. |
| Operational failure / recovery notes | [Incident response notes](../operations/incident-response-notes.md), [Runbook](../operations/runbook.md) | Existing artifacts; final failure and recovery evidence requires verification. |
| Security / governance evidence | [Security checklist](../security/security-governance-checklist.md), [Permission boundaries](../security/permission-boundaries.md), [Data handling notes](../security/data-handling-notes.md) | Existing artifacts; final governance evidence requires verification. |
| AI-use log and verification | [AI-use log](../ai/ai-use-log.md), [AI policy](../ai/ai-policy.md), [AI verification notes](../ai/ai-verification-notes.md) | Final AI-use entries and human verification require confirmation. |
| Traceability update | [Traceability summary](traceability-summary.md), [Requirements traceability](../planning/traceability.md), [Test evidence tracker](../../test-evidence/test-evidence-tracker.md) | Existing traceability records; final reconciliation pending. |
| Final workflow traceability evidence | [Workflow review](../reviews/workflow-review-traceability.md), [GitHub Issues](https://github.com/kadeejahi/Kadeeja-Group/issues), [Pull Requests](https://github.com/kadeejahi/Kadeeja-Group/pulls), [Commit History](https://github.com/kadeejahi/Kadeeja-Group/commits/main/) | Supports repository workflow and engineering traceability. |
| Presentation materials | [Presentation index](presentation-index.md), [Demo script](demo-script.md), [PR #67 — UI screenshots](https://github.com/kadeejahi/Kadeeja-Group/pull/67) | Presentation and demonstration evidence; final integration pending. |

**Integration Note:** Some artifact links reference files created or updated through separate Assignment 6 pull requests. These links may temporarily be unavailable until the corresponding changes are merged into the final release branch. All artifact links will require final verification against the approved release baseline.

 
## 4. Product and Implementation Evidence

### T-01 — Student Request Submission Form

- **Requirement:** REQ-001 — Student Support Request Submission.
- **Task:** T-01 — Create Student Request Submission Form.
- **Implementation PR:** [PR #62](https://github.com/kadeejahi/Kadeeja-Group/pull/62).
- **Application:** [src/student_request_form.py](../../src/student_request_form.py).
- **Template:** [src/templates/student_request_form.html](../../src/templates/student_request_form.html).
- **Styles:** [src/static/style.css](../../src/static/style.css).
- **Tests:** [tests/test_student_request_form.py](../../tests/test_student_request_form.py).
- **Recorded output:** [test-evidence/t01-test-results.txt](../../test-evidence/t01-test-results.txt).

The current implementation accepts a category and description through a Flask form and renders a preview. The source and test comments explicitly state that the request is not stored, authentication is not implemented, and full input validation is not covered.

### Recorded T-01 Test Results

| Test | Result |
|---|---|
| Form route loads | Passed |
| Expected fields and submit control display | Passed |
| Submitted sample values appear in response | Passed |
| Response identifies submission as preview-only | Passed |
| **Total** | **4 passed, 0 failed** |

- Recorded environment: Windows, Python 3.11.9, pytest 9.2.0.
- Recorded duration: 0.11 seconds.
- Reproduction: `python -m pytest tests/test_student_request_form.py -v`.

These tests verify the form and preview path only. They do not establish persistence, authentication, authorization, validation, request ownership, reviewer workflow, or end-to-end system correctness.

## 5. CI/CD Evidence

- **Workflow:** [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)
- **Platform:** GitHub Actions.
- **Configured runtime:** Python 3.11.
- **Triggers:** pushes to `main`, pull requests targeting `main`, and manual workflow dispatch.
- **Checks:** install dependencies, verify Python files exist, verify the tests directory exists, collect tests with pytest, and run pytest.

- **Final CI/CD evidence:** [CI Evidence](../testing/ci-evidence.md)
- **Workflow history:** [GitHub Actions](https://github.com/kadeejahi/Kadeeja-Group/actions)
- **Latest verified PR:** [PR #75](https://github.com/kadeejahi/Kadeeja-Group/pull/75)

### Observed workflow history

| Run | Date (UTC) | Event | Conclusion | Evidence |
|---|---|---|---|---|
| #35 | Nov. 22, 2026 | Pull request | Success | [Run #35](https://github.com/kadeejahi/Kadeeja-Group/actions/runs/45082860912) |
| #36 | Nov. 23, 2026 | Pull request | Success | [Run #36](https://github.com/kadeejahi/Kadeeja-Group/actions/runs/45091862127) |
| #37 | Nov. 23, 2026 | Pull request | Success | [Run #37](https://github.com/kadeejahi/Kadeeja-Group/actions/runs/45093272544) |
| #38 | Nov. 23, 2026 | Pull request | Success | [Run #38](https://github.com/kadeejahi/Kadeeja-Group/actions/runs/45112642875) |
| #39 | Nov. 24, 2026 | Pull request | Success | [Run #39](https://github.com/kadeejahi/Kadeeja-Group/actions/runs/45465767640) |
| #40 | Nov. 24, 2026 | Pull request | Success | [Run #40](https://github.com/kadeejahi/Kadeeja-Group/actions/runs/45466539682) |

A successful workflow conclusion is not, by itself, proof that every requirement is satisfied. Before submission, inspect the run details for the exact final commit and confirm test collection and execution.

Earlier CI evidence records a run that failed at the missing-Python-file check before pytest ran. That was a useful safeguard verification, not a passing application test. See [CI evidence](../testing/ci-evidence.md) and the [test evidence tracker](../../test-evidence/test-evidence-tracker.md).

## 6. Cycle 2 Change and Workflow Evidence

| Change | Evidence | What it demonstrates |
|---|---|---|
| T-01 request form and tests | [PR #62](https://github.com/kadeejahi/Kadeeja-Group/pull/62) | Initial user-facing implementation and four local tests |
| CI workflow | [PR #41](https://github.com/kadeejahi/Kadeeja-Group/pull/41), [workflow file](../../.github/workflows/ci.yml) | Automated checks configured for Python project |
| Test evidence tracker update | [PR #63](https://github.com/kadeejahi/Kadeeja-Group/pull/63) | Actual CI failure evidence and distinction between safeguard verification and test execution |
| Risk register release-decision fields | [PR #60](https://github.com/kadeejahi/Kadeeja-Group/pull/60) | Residual exposure, acceptance authority, evidence, treatment, owner, and reconsideration trigger |
| Architecture review updates | [PR #59](https://github.com/kadeejahi/Kadeeja-Group/pull/59) | Decision rationale, alternatives, tradeoffs, approval, and evidence expectations |
| Changed-file index since A4 | [PR #65](https://github.com/kadeejahi/Kadeeja-Group/pull/65) | Documentation-change traceability for Assignment 5 |
| Presentation index | Presentation index, PR #68 | Organizes presentation materials and supporting evidence. || Demo script | [PR #69](https://github.com/kadeejahi/Kadeeja-Group/pull/69) | Open at review time; verify merge |
| ADR decision validation | [PR #70](https://github.com/kadeejahi/Kadeeja-Group/pull/70) | Open at review time; verify merge |
| Final CI/CD evidence | [CI evidence](../testing/ci-evidence.md) | Documents successful automated test execution, remaining warnings, and deferred automated checks. |
| Final risk register | [Risk register](../planning/risk-register.md) | Documents residual risks, mitigation effectiveness, release acceptance, and follow-up responsibilities. |
| Known limitations | [Known limitations](known-limitations.md) | Documents remaining implementation, testing, and release limitations. |
| Changed-file summary since A5 | [Changed-file summary](changed-files-since-a5.md) | Consolidated record of Cycle 2 repository changes and team contributions. |
| Cycle 2 maturity targets | [Maturity index](cycle2-maturity-index.md) | Documents Cycle 2 maturity targets, improvements, and supporting evidence. |
| Operational readiness | [Runbook](../operations/runbook.md) | Documents application setup, troubleshooting, recovery procedures, and operational limitations. |
| Defect tracking | [Defect log](../quality/defect-log.md) | Documents identified defects and resolution status. |
| Cycle 2 learning summary | [Postmortem](../operations/postmortem-cycle1.md) | Documents lessons learned and improvements following Cycle 1. |
| Final release documentation | [Final release notes](final-release-notes.md) | Documents Cycle 2 accomplishments and release status. |
| Demo script | Demo script, PR #69 | Documents the demonstration sequence and supporting evidence. |
## 7. Risks, Limitations, and Operational Readiness

### Known limitations

- No database persistence in the current T-01 form.
- No authentication or authorization in the current T-01 form.
- No required-field input validation in the current T-01 route.
- No demonstrated student request retrieval or status tracking.
- No demonstrated reviewer management, updates, resolution, or request-history workflow.
- Production deployment, monitoring, backup, recovery, and operational support are not established by the reviewed evidence.

See [known limitations](known-limitations.md) and [risk register](../planning/risk-register.md).

### Operational and Governance Evidence

Cycle 2 operational and governance evidence is documented in the following repository artifacts:

- [Operational runbook](../operations/runbook.md)
- [Incident response notes](../operations/incident-response-notes.md)
- [Observability plan](../observability/observability-plan.md)
- [Runtime evidence](../observability/runtime-evidence.md)
- [Defect review](../quality/defect-review.md)
- [Defect log](../quality/defect-log.md)
- [Security and governance checklist](../security/security-governance-checklist.md)
- [Permission boundaries](../security/permission-boundaries.md)
- [Data handling notes](../security/data-handling-notes.md)

These artifacts support the final release assessment. Their existence does not independently establish production readiness. Final content verification, residual risk acceptance, and release baseline reconciliation remain necessary.
## 8. AI Accountability

The repository contains:
- [AI policy](../ai/ai-policy.md)
- [AI-use log](../ai/ai-use-log.md)
- [AI verification notes](../ai/ai-verification-notes.md)

The documented policy requires contributors to review AI recommendations for scope and architectural fit, understand the proposed change, and log AI use when it is incorporated into an artifact or activity. Update the log through the final release and confirm human verification for each entry.
