# Engineering Automation Catalogue

## 1. Purpose

This catalogue provides a central inventory of
AgriCommerce engineering automation.

Its objectives are to establish:

- Automation discoverability.
- Reusable implementation references.
- Clear ownership and responsibilities.
- Operational usage documentation.
- Regression testing requirements.
- Engineering competency development.
- Long-term portability.

Automation must not depend exclusively on
temporary terminal commands or conversation
history.

## 2. Automation ownership

| Repository | Responsibility |
|---|---|
| agricommerce-infrastructure | Infrastructure and general operational automation |
| agricommerce-platform | Engineering documentation and evidence automation |
| agricommerce-app | Application build, testing and release automation |
| agricommerce-gitops | Deployment and desired-state validation |

Shared automation should have a clearly defined
owner rather than being duplicated unnecessarily.

## 3. Verified automation baseline

Inventory date: 2026-11-30

Infrastructure source revision:

    d13daa46e5fe05a2de4145bc8130cc498d0ea621

Platform source revision at the latest recorded
publication checkpoint:

    da80c496bdb7e1cb33e1afdb0a74e4c31eb4a81d

| Metric | Recorded inventory |
|---|---:|
| Tracked infrastructure Bash scripts | 3 |
| Tracked infrastructure Python files | 2 |
| Infrastructure Bash source lines | 615 |
| Infrastructure Python source lines | 807 |
| Combined source lines | 1422 |
| Tracked infrastructure executable files | 3 |
| Tracked platform Bash scripts | 0 |
| Tracked platform Python files | 0 |

Source line counts include comments and blank lines.

The inventory does not establish code complexity,
code coverage or production readiness.

## 4. Existing permanent automation

### AUT-001 — Governance ruleset validation

| Property | Details |
|---|---|
| Language | Bash |
| Repository | agricommerce-infrastructure |
| Path | governance/github/scripts/validate-ruleset.sh |
| Source lines | 154 |
| Implementation | Implemented and validated |
| Operational scope | Read-only governance validation |
| Regression coverage | Existing |
| Detailed study | Pending |

Responsibilities:

- Discover the selected repository ruleset.
- Retrieve actual governance configuration.
- Normalize desired and actual policy.
- Detect configuration differences.
- Return an appropriate validation exit code.

### AUT-002 — Governance ruleset application

| Property | Details |
|---|---|
| Language | Bash |
| Repository | agricommerce-infrastructure |
| Path | governance/github/scripts/apply-ruleset.sh |
| Source lines | 252 |
| Implementation | Implemented and validated |
| Operational scope | Planning and authorized configuration changes |
| Regression coverage | Existing |
| Detailed study | Pending |

Responsibilities:

- Discover the existing governance state.
- Identify required configuration changes.
- Provide read-only planning.
- Control creation and reconciliation.
- Verify resulting remote configuration.
- Avoid unnecessary repeated updates.

### AUT-003 — Multi-repository governance auditing

| Property | Details |
|---|---|
| Language | Bash |
| Repository | agricommerce-infrastructure |
| Path | governance/github/scripts/audit-repositories.sh |
| Source lines | 209 |
| Implementation | Implemented and validated |
| Operational scope | Read-only aggregate auditing |
| Regression coverage | Existing |
| Detailed study | Pending |

Responsibilities:

- Iterate through the managed repository inventory.
- Invoke the existing governance validator.
- Classify individual validation results.
- Continue evaluating remaining repositories.
- Generate aggregate compliance results.

### AUT-004 — Ruleset regression testing

| Property | Details |
|---|---|
| Language | Python |
| Repository | agricommerce-infrastructure |
| Path | tests/governance/test_ruleset_automation.py |
| Source lines | 508 |
| Test methods | 13 |
| Implementation | Implemented and validated |
| Detailed study | Pending |

Responsibilities:

- Test successful governance validation.
- Test configuration drift detection.
- Test planning and reconciliation.
- Simulate selected API failures.
- Verify operational failure handling.
- Detect regression in executable behaviour.

### AUT-005 — Audit regression testing

| Property | Details |
|---|---|
| Language | Python |
| Repository | agricommerce-infrastructure |
| Path | tests/governance/test_audit_automation.py |
| Source lines | 299 |
| Test methods | 8 |
| Implementation | Implemented and validated |
| Detailed study | Pending |

Responsibilities:

- Test aggregate compliance reporting.
- Test configuration drift classification.
- Test operational error precedence.
- Test invalid execution dependencies.
- Verify repository iteration behaviour.

## 5. Automation technical debt

Several supporting engineering activities have
previously been implemented using temporary
Bash and Python execution blocks.

These include:

- Execution-context validation.
- Acceptance tracker validation.
- Evidence collection.
- Metadata extraction.
- Markdown link validation.
- Report generation.
- Checksum verification.
- Guarded commit and publication.

Successful temporary execution does not establish
a permanent reusable automation implementation.

These capabilities must be progressively
consolidated into documented and tested utilities.

Historical execution references must be retained
separately from reusable implementations.

## 6. Proposed reusable automation toolkit

| ID | Utility | Proposed owner | Status |
|---|---|---|---|
| AUT-006 | Execution-context validation | Infrastructure | Planned |
| AUT-007 | Evidence collection | Infrastructure | Planned |
| AUT-008 | Checksum verification | Infrastructure | Planned |
| AUT-009 | Evidence metadata extraction | Infrastructure | Planned |
| AUT-010 | Markdown validation | Platform | Planned |
| AUT-011 | Acceptance tracker validation | Platform | Planned |
| AUT-012 | Governance report generation | Platform | Planned |
| AUT-013 | Guarded Git commit | Infrastructure | Planned |
| AUT-014 | Guarded Git publication | Infrastructure | Planned |
| AUT-015 | Toolkit regression testing | Respective tool owner | Planned |

Proposed identifiers do not imply that the
corresponding utilities already exist.

Interfaces and implementation boundaries will
be finalized during their respective engineering
exercises.

## 7. Automation engineering contract

Each permanent automation utility should
document the following:

1. Purpose and supported use cases.
2. Required dependencies.
3. Supported execution environment.
4. Input arguments and configuration.
5. Expected outputs.
6. Exit-code contract.
7. Implementation algorithm.
8. Read-only or write operation classification.
9. Safety controls.
10. Positive and negative test scenarios.
11. Portability assumptions.
12. Known limitations.
13. Operational usage examples.
14. Engineering design rationale.

## 8. Portability requirements

Reusable utilities should avoid unnecessary
dependencies on:

- Personal workstation paths.
- Hardcoded repository owners.
- Historical Git commit identifiers.
- Temporary session variables.
- Undocumented environment configuration.
- Interactive shell history.

Project-specific requirements should be supplied
through documented arguments or configuration.

Portability must be demonstrated through
testing rather than assumed from implementation.

## 9. Automation competency development

Successful script execution is only one
part of engineering competency.

The learning acceptance model includes:

| Competency | Expected capability |
|---|---|
| Read | Understand implementation structure |
| Explain | Describe important commands and logic |
| Write | Independently reproduce essential logic |
| Modify | Adapt automation to a new requirement |
| Test | Validate successful and unsuccessful outcomes |
| Troubleshoot | Diagnose and resolve defects |
| Defend | Explain design decisions and limitations |

Competency results are maintained separately
from automation implementation status.

## 10. Progressive scripting methodology

New automation should be developed through
small, understandable engineering increments.

The preferred sequence is:

1. Define the operational problem.
2. Inspect relevant commands and output.
3. Define the expected algorithm.
4. Implement small code components.
5. Introduce reusable functions.
6. Add argument validation.
7. Handle operational failures.
8. Establish automated regression tests.
9. Document usage and limitations.
10. Validate portability.
11. Review and publish the implementation.

Existing stable automation should not be
rewritten without a defined engineering need.

## 11. Evidence and sensitive information

Public automation documentation must not
contain credentials, private keys, access
tokens or unauthorized private evidence.

Raw execution evidence and private learning
material remain excluded from public Git
tracking.

Reusable scripts may be published after
appropriate review.

Private evidence and learning material
require a separate secure backup strategy.

## 12. Related engineering documentation

- [Master Engineering Acceptance Tracker](../acceptance/MASTER-ACCEPTANCE-TRACKER.md)
- [Phase 1 Engineering Acceptance Tracker](../acceptance/PHASE-01-ACCEPTANCE.md)
- [Engineering Incident Register](../incidents/README.md)
- [Governance drift and reconciliation evidence](../evidence/governance/GOV-004-drift-reconciliation.md)
- [Governance regression evidence](../evidence/governance/GOV-007-regression-testing.md)
- [Multi-repository audit evidence](../evidence/governance/GOV-008-governance-audit.md)

Infrastructure implementation repository:

https://github.com/Oluadepe/agricommerce-infrastructure

## 13. Maintenance requirements

This catalogue must be updated when:

- New automation is introduced.
- Existing automation is retired.
- Ownership changes.
- Supported interfaces change.
- Validation status changes.
- Portability is demonstrated.
- Supporting documentation becomes available.

The catalogue is an engineering inventory,
not a claim of exhaustive automation coverage
or complete production readiness.
