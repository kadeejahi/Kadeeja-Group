# CampusConnect — Final Release Notes

## 1. Release Overview

CampusConnect is a student support request and workflow management application intended to centralize the submission, review, tracking, communication, and resolution of student support requests.

The Cycle 2 implementation establishes an initial student-facing request submission experience. A student can open the form, select a request category, enter a description, submit the form, and see a preview of the entered information.

The current implementation is intentionally narrower than the complete system described in the requirements and architecture documents. The form does **not** persist requests, authenticate users, authorize access, or validate required input. The current release should therefore be described as an initial submission-interface prototype, not as a complete request-management system.

## 2. What Is Included

### T-01 — Student Request Submission Form

- Implemented a Flask application entry point in `src/student_request_form.py`.
- Added a student-facing HTML form with a category field, description field, and submit action.
- Added CSS styling in `src/static/style.css`.
- Added a POST handling path that displays submitted values as a preview.
- The page explicitly identifies the result as a preview and communicates that it has not been saved.
- Added four automated tests in `tests/test_student_request_form.py`.

**Related requirement:** REQ-001 — Student Support Request Submission.

**Implementation evidence:**
- [T-01 implementation](../../src/student_request_form.py)
- [Student request form template](../../src/templates/student_request_form.html)
- [Form styling](../../src/static/style.css)
- [T-01 automated tests](../../tests/test_student_request_form.py)
- [T-01 pull request #62](https://github.com/kadeejahi/Kadeeja-Group/pull/62)

## 3. Testing and Verification

The repository contains a local test execution record for the T-01 submission form.

| Test | What it verifies | Recorded result |
|---|---|---|
| `test_request_form_loads` | The form route responds successfully and the page title is present | Passed |
| `test_request_form_displays_fields` | Category and description fields and the submit control are present | Passed |
| `test_request_form_receives_submission` | Submitted sample values are received and displayed in the response | Passed |
| `test_submission_is_identified_as_preview` | The response identifies the content as a preview and does not claim it was saved | Passed |

**Recorded execution:** Four tests passed in 0.11 seconds using Python 3.11.9 and pytest 9.2.0 on Windows. See [T-01 test results](../../test-evidence/t01-test-results.txt).

**Reproduction command:**

```bash
python -m pytest tests/test_student_request_form.py -v
```

The CI workflow is configured in `.github/workflows/ci.yml` to install dependencies, verify that Python files and a tests directory exist, collect tests, and run pytest. GitHub Actions runs #35–#40 show successful workflow conclusions on pull-request activity in November 2026. A successful workflow result should be interpreted in the context of the tested commit and job logs; it does not establish that unimplemented requirements are satisfied.

Earlier CI evidence also records a run that failed because no Python files were detected. That failure demonstrated the missing-file safeguard, not application correctness. See [CI evidence](../testing/ci-evidence.md) and [test evidence tracker](../../test-evidence/test-evidence-tracker.md).

## 4. Changes and Engineering Improvements Since Cycle 1

Cycle 2 work expanded beyond feature implementation into more reviewable engineering evidence:

- Implemented the initial T-01 form and added four focused automated tests (PR #62).
- Added a recorded local test result and connected the implementation to REQ-001.
- Improved the test evidence tracker to distinguish planned tests from tests actually executed and to preserve execution details.
- Added a changed-file index for work since Assignment 4 and linked documentation changes to pull requests.
- Improved risk-register release-decision fields, including residual exposure, acceptance authority, evidence, treatment, ownership, and reconsideration triggers (PR #60).
- Improved architectural decision tracking and review expectations (PR #59); further decision-validation work is present in open PR #70 and must not be treated as merged until it is merged.
- Configured the CampusConnect GitHub Actions workflow and strengthened checks for missing Python files and test discovery (PR #41 and subsequent CI evidence).

These improvements make the repository more inspectable. They do not mean that all planned application features or all maturity targets are complete.

## 5. Known Limitations and Residual Risks

| ID | Limitation / risk | Current impact | Release treatment / next step |
|---|---|---|---|
| DL-01 | No database persistence in the T-01 form | Submitted information is displayed as a preview and is not retained after the request | Defer full submission completion until persistence and retrieval are implemented and tested |
| RR-01 | Request submission is not complete against REQ-001 | Required-field validation and association with the submitting student are not implemented | Keep end-to-end requirement status Not Verified; implement validation, identity association, persistence, and tests |
| RR-02 | Request status visibility is not implemented in the current feature slice | Students cannot yet track saved request statuses through this implementation | Defer until request storage and status workflow exist |
| RR-03 | Full integration is not demonstrated | The current feature slice does not demonstrate the complete student/reviewer workflow | Execute integration and system tests when the remaining components are integrated |
| RR-04 | Architectural decisions and their approval state require final confirmation | The repository contains decision-tracking work; PR #70 remains open in the reviewed state | Confirm approved decisions and merge status before representing them as final |
| R-11 | Testing remains incomplete against the full requirements | Four tests cover only the form page and preview behavior | Keep broader acceptance, authorization, persistence, workflow, and integration tests open |
| R-14 | Schedule / scope risk | The task plan contains a broader backlog than the implemented T-01 slice | Reconcile task-plan statuses and explicitly defer work that will not ship |
| R-15 | Requirement compliance risk | A working form preview does not satisfy the complete REQ-001 acceptance criteria | Do not mark REQ-001 complete until all acceptance criteria are evidenced |

### Explicitly Not Included in This Release

- User authentication and account management.
- Student-to-request ownership association.
- Database persistence and retrieval.
- Required-field and server-side input validation.
- Student request history and status tracking.
- Reviewer request queue, reviewer authorization, assignment, and request management.
- Comments, internal notes, notifications, and resolution workflow.
- Production deployment, production monitoring, backup, and recovery validation.

These items are either described as requirements or architectural goals but are not demonstrated by the T-01 implementation evidence reviewed for this draft.

## 6. Security and Operational Considerations

The current form is a local demonstration slice, not a production service. Authentication, authorization, persistence, and input validation are not implemented in the current route. Do not expose the application to real student submissions or treat it as a system of record.

The source runs Flask with `debug=True` when invoked directly. This is a local-development convenience and must be disabled or replaced with a production-appropriate server configuration before any deployment beyond a controlled development environment.




