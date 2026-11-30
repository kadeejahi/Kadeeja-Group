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
| Final release notes | [final-release-notes.md](final-release-notes.md) | Draft prepared; confirm final baseline and release approval |
| Postmortem / Cycle 2 learning summary | [../operations/postmortem-cycle1.md](../operations/postmortem-cycle1.md) | Draft prepared; add actual retrospective and presentation feedback |
| Assignment 6 final evidence README | [assignment6-final-release-package.md](assignment6-final-release-package.md) | This file |
| Final release baseline | [A5 Cycle 1 release](https://github.com/kadeejahi/Kadeeja-Group/releases/tag/A5-cycle1-release) | Existing baseline only; create and verify A6 tag |
| Changed files since A5 | [changed-files-since-a5.md](changed-files-since-a5.md) | **Not found** under this exact path; existing index is `changed-files-since-a4.md` |
| Cycle 2 maturity target disposition | [task plan](../planning/task-plan.md), [risk register](../planning/risk-register.md) | Reconcile statuses; confirm formal target dispositions |
| Final test evidence | [test evidence tracker](../../test-evidence/test-evidence-tracker.md), [T-01 test output](../../test-evidence/t01-test-results.txt) | T-01 evidence exists; full-system coverage remains incomplete |
| CI/CD evidence | [CI evidence](../testing/ci-evidence.md), [CI workflow](../../.github/workflows/ci.yml) | Workflow configured; inspect final run logs and exact commit |
| Defect review | [defect review](../quality/defect-review.md) | Current file is a placeholder; populate or explicitly state no reviewed defects |
| Risk register / residual risks | [risk register](../planning/risk-register.md), [known limitations](known-limitations.md) | Existing artifacts; confirm owners and release acceptance |
| Observability evidence | [observability directory](../observability/) | Review actual files; runtime evidence not established by the T-01 artifacts inspected |
| Runbook / operational readiness | [runbook](../operations/runbook.md) | Current file is a placeholder; local run steps can be added, production operations not established |
| Security / governance evidence | [security checklist](../security/security-governance-checklist.md), [permission boundaries](../security/permission-boundaries.md) | Current files are placeholders; authentication and authorization are not implemented in T-01 |
| AI-use log and verification | [AI-use log](../ai/ai-use-log.md), [AI policy](../ai/ai-policy.md), [AI verification notes](../ai/ai-verification-notes.md) | Existing artifacts; update through final release and verify entries |
| Traceability | [traceability summary](traceability-summary.md), [requirements traceability](../planning/traceability.md), [test tracker](../../test-evidence/test-evidence-tracker.md) | Existing records need final reconciliation |
| Presentation materials | [PR #68 — presentation index](https://github.com/kadeejahi/Kadeeja-Group/pull/68), [PR #69 — demo script](https://github.com/kadeejahi/Kadeeja-Group/pull/69) | Both were open at review time; verify merge and final files |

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
| Presentation index | [PR #68](https://github.com/kadeejahi/Kadeeja-Group/pull/68) | Open at review time; verify merge |
| Demo script | [PR #69](https://github.com/kadeejahi/Kadeeja-Group/pull/69) | Open at review time; verify merge |
| ADR decision validation | [PR #70](https://github.com/kadeejahi/Kadeeja-Group/pull/70) | Open at review time; verify merge |

## 7. Risks, Limitations, and Operational Readiness

### Known limitations

- No database persistence in the current T-01 form.
- No authentication or authorization in the current T-01 form.
- No required-field input validation in the current T-01 route.
- No demonstrated student request retrieval or status tracking.
- No demonstrated reviewer management, updates, resolution, or request-history workflow.
- Production deployment, monitoring, backup, recovery, and operational support are not established by the reviewed evidence.

See [known limitations](known-limitations.md) and [risk register](../planning/risk-register.md).

### Operational and governance artifacts requiring completion

The reviewed repository contains placeholder or incomplete files for the runbook, defect review, test cases, security governance checklist, and permission boundaries. Populate these with project-specific evidence or explicitly record why they are not applicable / deferred. Do not imply operational readiness from a file's existence alone.

## 8. AI Accountability

The repository contains:
- [AI policy](../ai/ai-policy.md)
- [AI-use log](../ai/ai-use-log.md)
- [AI verification notes](../ai/ai-verification-notes.md)

The documented policy requires contributors to review AI recommendations for scope and architectural fit, understand the proposed change, and log AI use when it is incorporated into an artifact or activity. Update the log through the final release and confirm human verification for each entry.