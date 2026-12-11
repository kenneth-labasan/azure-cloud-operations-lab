# AZ-001 — Implementation Checkpoint Tracker

## Purpose

This document tracks implementation progress, verification
results, documentation activities, and project milestones.

A checkpoint is marked as passed only after its expected
results have been verified.

## Status Legend

| Status | Meaning |
|---|---|
| Pending | Task has not started |
| In Progress | Task is currently being performed |
| Passed | Expected results have been verified |
| Failed | Expected results were not achieved |
| Blocked | Task cannot proceed due to a dependency |
| Skipped | Task intentionally excluded |

## Checkpoint Categories

| Code | Category |
|---|---|
| CFG | Configuration |
| VAL | Verification |
| TRB | Troubleshooting |
| EVD | Evidence collection |
| DOC | Documentation |
| GIT | Version control |
| SEC | Security review |
| CST | Cost verification |
| END | Phase completion |

## Phase 0 — Repository and Documentation Setup

| Checkpoint | Description | Status |
|---|---|---|
| P0-CFG01 | Create GitHub repository | Passed |
| P0-VAL01 | Verify repository creation | Passed |
| P0-CFG02 | Clone repository locally | Passed |
| P0-VAL02 | Verify Git configuration | Passed |
| P0-DOC01 | Create project README | Passed |
| P0-DOC02 | Create project plan and checkpoint tracker | Passed |
| P0-SEC01 | Configure gitignore and review privacy | Passed |
| P0-GIT01 | Commit and push initial documentation | Passed |
| P0-VAL03 | Verify published documentation | Passed |
| P0-END | Phase 0 completion | Passed |

## Phase 0 — Verification Records

### P0-GIT01

- Initial project documentation committed successfully.
- Commit ID: dc29473.
- Commit message: docs: initialize Azure cloud operations lab.
- Local main branch synchronized with origin/main.
- Repository working tree verified as clean.
- Documentation successfully published to GitHub.

Result: Passed.

### P0-VAL03

- Public repository accessibility verified.
- README rendered successfully.
- Project badges displayed correctly.
- Documentation directory accessible.
- Project implementation plan rendered successfully.
- Checkpoint tracker rendered successfully.
- Visible Markdown tables displayed correctly.
- Commit associated with the GitHub profile.
- README documentation navigation verified.

Result: Passed.

### P0-END

- Repository initialized and cloned successfully.
- Git configuration verified.
- Repository security controls configured.
- Initial project documentation published.
- Documentation workflow established.
- Phase 0 implementation objectives achieved.
- No Azure resources deployed during Phase 0.

Result: Passed.

### P0-CFG01 and P0-VAL01

- GitHub repository created successfully.
- Repository visibility: Public.
- Default branch: main.
- Initial README created.
- Initial commit: 720e045.

Result: Passed.

### P0-CFG02

- Repository cloned successfully using HTTPS.
- Local environment: Windows PowerShell 5.1.
- Git version: 2.56.0.windows.2.
- Local branch: main.
- Remote origin verified.
- Local repository synchronized with origin/main.
- Working tree initially clean.

Result: Passed.

### P0-VAL02

- Git username configured.
- Git email configured.
- Global Git configuration verified.
- Git Credential Manager configured.

Git push authentication remains unverified.

Result: Passed.

### P0-DOC01

- Project README updated.
- Git detected modification to README.md.
- Files changed: 1.
- Insertions: 164.
- Deletions: 2.
- Changes remain unstaged.

Markdown rendering will be reviewed during publication
verification.

Result: Passed for local file modification.

### P0-DOC02

- Project implementation plan created.
- Implementation checkpoint tracker created.
- Documentation directory verified.
- Both Markdown files detected by Git.
- Project requirements and proposed architecture documented.
- Documentation changes remain unstaged.

Result: Passed for local file creation.

### P0-SEC01

- Repository-level .gitignore configured.
- Environment variable exclusion verified.
- SSH private key exclusion verified.
- Terraform state file exclusion verified.
- Unsanitized screenshot exclusion verified.
- Approved technical screenshot paths remain eligible
  for version control.
- GitHub-provided noreply email configured locally.
- Existing global Git configuration retained.

Result: Passed.

Note: Ignore rules provide preventive protection but do
not replace manual security reviews before committing files.

## Phase 1 — Azure Account and Cost Governance

| Checkpoint | Description | Status |
|---|---|---|
| P1-VAL01 | Verify Azure subscription | In Progress |
| P1-CST01 | Verify free account eligibility and credits | Pending |
| P1-CST02 | Review spending limit and billing protection | Pending |
| P1-CFG01 | Select Azure deployment region | Pending |
| P1-CFG02 | Create resource group | Pending |
| P1-CFG03 | Configure resource tags | Pending |
| P1-CFG04 | Configure budget notifications if supported | Pending |
| P1-VAL02 | Validate governance configuration | Pending |
| P1-EVD01 | Collect technical evidence | Pending |
| P1-DOC01 | Create cost governance documentation | Pending |
| P1-GIT01 | Commit and push Phase 1 documentation | Pending |
| P1-END | Phase 1 completion | Pending |

## Overall Project Progress

| Phase | Status |
|---|---|
| P0 - Repository and Documentation | Completed |
| P1 - Account and Cost Governance | In Progress |
| P2 - Virtual Networking | Pending |
| P3 - Compute Deployment | Pending |
| P4 - Monitoring and Alerting | Pending |
| P5 - Incident Simulation | Pending |
| P6 - Cleanup and Review | Pending |

## Open Items

| ID | Description | Status |
|---|---|---|
| OPEN-001 | Azure subscription eligibility | Pending |
| OPEN-002 | Azure deployment region | Pending |
| OPEN-003 | Free-tier resource availability | Pending |
| OPEN-004 | Git push authentication | Resolved |
| OPEN-005 | Git commit email privacy review | Resolved |
| OPEN-006 | Published Markdown rendering | Resolved |

## Documentation Policy

Technical screenshots will be published only when they
provide meaningful implementation or verification evidence.

Screenshots containing sensitive information must be
sanitized before publication.

Checkpoint verification screenshots that do not contribute
to the technical portfolio may remain unpublished.