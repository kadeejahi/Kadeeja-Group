# Risk Register

## Status Definitions

- **Open:** An active risk that requires mitigation or further action.
- **Monitoring:** Mitigation measures are in place, but the risk could still occur.
- **Closed:** The risk is no longer a risk.

  
| ID | Risk | Trigger | Probability |  Impact | Mitigation | Owner | Status |
| --- | --- | --- | --- | --- | --- | -- | -- |
| R-01 | Features take longer to implement than estimated | A task approaches or exceeds its high estimate without being completed | Medium | High | Re-estimate the affected work, review priorities, and adjust the schedule or scope if necessary | Camille Hart | Monitoring |
| R-02 | Project scope becomes larger than the team can realistically complete | New features or requirements continue to be added beyond the agreed project scope | Medium | High | Review proposed changes against the project scope and defer lower-priority features when necessary | Dean Ahmeti | Monitoring |
| R-03 | Requirements are unclear or change during development | Team members cannot determine expected behavior or new requirements conflict with existing plans | Medium | High | Review and clarify requirements as a team, update acceptance criteria, and document significant changes | Dathal Guzman | Monitoring |
| R-04 | Integration problems occur when combining team members' work | Features work individually but fail or conflict after being integrated | Medium | High | Integrate work regularly, use pull requests, and establish integration checkpoints instead of waiting until the end | Kadeeja Labaran | Monitoring |
| R-05 | Git merge conflicts interfere with development | Multiple team members modify the same files or components at the same time | Medium | Medium | Use feature branches, pull frequently, communicate about shared files, and resolve conflicts through reviewed pull requests | Sam Stewart | Monitoring |
| R-06 | A team member becomes unavailable or falls behind | Assigned work misses planned checkpoints or a team member cannot complete assigned work | Medium | High | Assign backup owners, communicate problems early, and redistribute work when necessary | Edgar Sanchez | Monitoring |
| R-07 | Dependencies prevent tasks from starting or finishing on time | A task cannot continue because another required task or component is incomplete | Medium | Medium | Identify dependencies during planning, prioritize blocking work, and track dependencies in GitHub Issues and the task plan | Dathal Guzman | Monitoring |
| R-08 | Bugs or unexpected technical problems delay development | Features fail testing or implementation reveals unexpected technical complexity | High | High | Test throughout development, reserve time for debugging, and re-estimate affected tasks when necessary | Camille Hart | Monitoring |
| R-09 | Team members have difficulty implementing unfamiliar technology or functionality | Development takes significantly longer because additional research or learning is required | Medium | Medium | Identify unfamiliar areas early, research before implementation, collaborate as a team, and adjust estimates when needed | Dean Ahmeti | Monitoring |
| R-10 | Project documentation becomes outdated | Requirements, planning documents, or GitHub Issues no longer reflect the project's actual implementation or status | Medium | Medium | Review documentation at regular checkpoints and update affected artifacts whenever important project decisions or changes occur | Edgar Sanchez | Closed |
| R-11 | Testing is incomplete or delayed | Features are considered complete without sufficient testing or verification evidence | Medium | High | Include testing in task planning and estimates and require verification before work is considered complete | Dathal Guzman | Open |
| R-12 | Pull requests or code reviews delay progress | Completed work remains unmerged because reviews are delayed or unresolved changes remain | Medium | Medium | Assign reviewers, keep pull requests manageable, and account for review time in the project schedule | Camille Hart | Monitoring |
| R-13 | Team communication problems lead to duplicated or conflicting work | Multiple members unknowingly work on the same task or have different understandings of responsibilities | Medium | Medium | Maintain clear task ownership, use GitHub Issues/Projects, and discuss progress and blockers during team meetings | Kadeeja Labaran | Monitoring |
| R-14 | Project schedule falls behind planned milestones | Multiple tasks or milestones are not completed by their target dates | Medium | High | Review progress regularly, re-estimate remaining work, redistribute tasks, and defer lower-priority scope if necessary | Sam Stewart | Open |
| R-15 | Completed functionality does not satisfy the original requirement | Testing or review shows that implementation does not meet its acceptance criteria | Medium | High | Maintain requirement-to-task traceability and verify completed features against their acceptance criteria before closing them | Kadeeja Labaran | Monitoring |


## Release Decision Notes

## Release Decision Notes — Cycle 2

This section documents remaining risks at the end of Cycle 2, including mitigation effectiveness, residual exposure, release acceptance authority, supporting evidence, and follow-up responsibilities.

### R-02 — Scope Expansion

- **Status:** Monitoring
- **Mitigation Effectiveness:** Partially effective. Integration with other university systems is explicitly excluded from the project scope.
- **Residual Exposure:** Additional functionality or last-minute changes may exceed the team's remaining capacity.
- **Evidence Reviewed:** `known-limitations.md` and the documented exclusion of external university system integration.
- **Release Treatment:** Prioritize agreed release functionality and defer additional features.
- **Follow-Up Owner:** Dean Ahmeti.
- **Reconsideration Trigger:** New requirements or changes that exceed the agreed release scope.

### R-04 — Integration Problems

- **Status:** Monitoring
- **Mitigation Effectiveness:** Partially demonstrated through successful CI execution and automated testing.
- **Residual Exposure:** Integration issues may remain outside the current automated testing scope.
- **Evidence Reviewed:** `ci-evidence.md`, CI Run #48, and PR #75.
- **Release Treatment:** Review integration evidence before confirming final release readiness.
- **Follow-Up Owner:** Kadeeja Labaran.
- **Reconsideration Trigger:** Failed integration tests or functionality failures after merging changes.

### R-08 — Technical Bugs

- **Status:** Monitoring
- **Mitigation Effectiveness:** Partially effective. Four automated tests passed, providing verification within the tested functionality.
- **Residual Exposure:** Undetected defects may remain in functionality not covered by automated tests.
- **Evidence Reviewed:** `ci-evidence.md` and CI Run #48.
- **Release Treatment:** Review the defect log and document unresolved defects or limitations before release.
- **Follow-Up Owner:** Camille Hart.
- **Reconsideration Trigger:** Newly identified defects or failed automated tests.

### R-11 — Incomplete Testing

- **Status:** Open
- **Mitigation Effectiveness:** Partially effective. The CI workflow now enforces test collection and execution, with four automated tests passing successfully.
- **Residual Exposure:** Automated test coverage remains limited. Complete requirement verification, integration testing, and additional quality and security checks have not been confirmed.
- **Evidence Reviewed:** `ci-evidence.md`, `.github/workflows/ci.yml`, and CI Run #48.
- **Release Treatment:** Document testing limitations and verify remaining release-critical requirements.
- **Follow-Up Owner:** Dathal Guzman.
- **Reconsideration Trigger:** Failed tests, missing acceptance evidence, or changes to the final release baseline.

### R-14 — Schedule Delays

- **Status:** Open
- **Mitigation Effectiveness:** Not fully verified. Additional automated quality and security checks were deferred due to time constraints.
- **Residual Exposure:** Remaining implementation, verification, or documentation tasks may not be completed before the final release deadline.
- **Evidence Reviewed:** `ci-evidence.md` and documented deferred checks.
- **Release Treatment:** Prioritize release-critical tasks and document unfinished or deferred work.
- **Follow-Up Owner:** Sam Stewart.
- **Reconsideration Trigger:** Missed release milestones or incomplete release-critical deliverables.

### R-15 — Requirement Compliance Risk

- **Status:** Monitoring
- **Mitigation Effectiveness:** Partially effective. Automated tests provide evidence supporting student request form functionality.
- **Residual Exposure:** Completed functionality may not fully satisfy its original requirements or acceptance criteria.
- **Evidence Reviewed:** `ci-evidence.md` and CI Run #48. Complete requirement-level acceptance evidence remains pending verification.
- **Release Treatment:** Correct, limit, or defer functionality that does not satisfy its acceptance criteria. Any release with a known limitation requires documented approval.
- **Follow-Up Owner:** Kadeeja Labaran.
- **Reconsideration Trigger:** Failed acceptance tests, newly identified requirement gaps, or unresolved compliance concerns.

## Final Residual Risk Acceptance

The remaining open and monitored risks must be reviewed before final release approval. Successful CI execution supports release readiness within the verified testing scope but does not eliminate all remaining risks.

- **Proposed Acceptance Authority:** Team Lead, subject to team confirmation.
- **Approval Status:** Pending confirmation.
- **Approval Date:** Pending.
- **Approval Evidence:** Pending documented team release decision.
- **Related Documentation:** `known-limitations.md`, `ci-evidence.md`, requirement traceability records, and the defect log.

Risk owners remain responsible for monitoring their assigned risks and reporting findings that require reconsideration of the release decision.

### (Template)  R-XX - [Risk Title]

-**Residual Exposure:** [What risk remains after mitigation measures have been applied?]
-**Acceptance Authority:** [Who is authorized to accept the remaining risk at release, and where is that authority documented?]
-**Evidence Reviewed:** [What testing results, documentation, or review records support the release decision?]
-**Release Treatment:** [Will the affected functionality be corrected, limited, deferred to Cycle 2, or released with an approved known limitation?]
-**Cycle 2 Follow-Up Owner:** [Who is responsible for addressing any remaining issues during Cycle 2?]
-**Reconsideration Trigger:** What event, failed test, or new finding would require the team to reconsider the release decision?]



### R-15 — Requirement Compliance Risk

- **Residual Exposure:** Completed functionality may not fully satisfy its original requirements or acceptance criteria, even after testing and review.
- **Acceptance Authority:** Pending team confirmation. An authorized release approver must be identified before accepting the remaining risk.
- **Evidence Reviewed:** Requirement traceability records, acceptance-test results, and relevant PR reviews. Specific evidence links are pending verification.
- **Release Treatment:** Functionality that does not satisfy acceptance criteria must be corrected, limited, or deferred to Cycle 2. Any decision to release with a known limitation requires documented approval.
- **Cycle 2 Follow-Up Owner:** Pending team assignment. Kadeeja Labaran remains the current risk owner.
- **Reconsideration Trigger:** Failed acceptance tests, newly identified requirement gaps, or unresolved compliance concerns identified before release.


