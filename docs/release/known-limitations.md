# Known Limitations ⟢

## Purpose
This will be used to record the known limitations and what CampusConnect will not include for the cycle, what work has been delayed and what still needs to be checked before the system is ready.

## Known Limitations

| ID | Feature | Reason |
| --- | --- | --- |
| DL-01 | Other University Systems | Connecting CampusConnect to other university systems is outside the scope.

## Deferred Defects

| ID | Limitations | Impact | Reason for Delay | Owner | Status
| --- | --- | --- | --- | --- | --- |
| N/A | None Confirmed | N/A | N/A | N/A | N/A |

## Release Readiness Concerns

| ID | Concern | Why It Matters | Next Step |
| --- | --- | --- | --- |
| RR-01 | Request Submission | Students should be able to submit requests and save information correctly | Execute TEST-01 (REQ-001) to verify successful request submission and confirm the request is associated with the submitting student. Record the actual result and supporting evidence in test-evidence-tracker.md. | 
| RR-02 | Request Status Visibility | Students must be able to see the correct status of their requests. | Verify request status updates and visibility through the relevant requirement tests. |
| RR-03 | Integration and Testing | Different parts of the system must work together without errors. | Reveiw integration tests and Github Cl results. |
| RR-04 | Architectural Decisions | Important technical decisions must be confirmed and documented. | Review the latest approved architecture decisions and supporting evidence. |


### RR-01 — Request Submission Verification

- **Related Requirement:** REQ-001 — Student Request Submission.
- **Related Test:** TEST-01 — Submit a request with all required information.
- **Expected Result:** The request is created and associated with the submitting student.
- **Current Status:** Partially Verified — four automated student request form tests passed during CI Run #48. Complete request persistence and association with the submitting student remain unverified.
- **Required Evidence:** Executed test result, tester, execution date, tested commit, actual outcome, and supporting logs or screenshots.
- **Release Condition:** RR-01 remains unresolved until TEST-01 has been executed and the expected behavior is verified with inspectable evidence.
- **Follow-Up:** Confirm TEST-01 execution and record the actual outcome and supporting evidence in test-evidence-tracker.md.


 ## Release Readiness Confirmations
 
 ★ The team must confirm that the features work right before considering everything to be ready.

 # Before release:
- [ ] Verify that all required features meet their acceptance criteria.
- [ ] Confirm that student and reviewer permissions work correctly.
- [ ] Review test results and integration checks.
- [ ] Document any unfinished work or known defects so the team understands what still needs to be completed. 

## Final Release Limitations — Cycle 2

The CampusConnect CI workflow successfully executed four automated tests. However, successful CI execution does not independently establish complete application correctness, integration readiness, or security.

Additional automated quality and security checks were deferred due to project time constraints. Remaining risks, unresolved defects, and incomplete requirement verification must be reviewed before final release approval.

Any accepted release limitations must be documented alongside the final residual risk acceptance decision in `risk-register.md`.


## Related Risks 

| Risk ID | Risk | Related Concern |
|---------|------|-----------------|
| R-03 | Unclear requirements | RR-04 |
| R-04 | Integration problems | RR-03 |
| R-05 | Git merge conflicts | RR-03 |
| R-08 | Technical bugs | RR-01, RR-02, RR-03 |
| R-10 | Outdated documentation | RR-04 |
| R-11 | Incomplete testing | RR-01, RR-02, RR-03 |
| R-14 | Schedule delays | RR-03 |
| R-15 | Requirements not met | RR-01, RR-02 |



