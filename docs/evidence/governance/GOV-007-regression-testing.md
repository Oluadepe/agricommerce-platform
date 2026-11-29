
# GOV-006 and GOV-007 — Operational Failure Injection and Governance Regression Testing

## AgriCommerce Platform Engineering Evidence

## 1. Evidence metadata

| Property | Details |
|---|---|
| Primary evidence ID | GOV-007 |
| Related engineering requirement | GOV-006 |
| Engineering phase | PH-01 |
| Environment | Isolated local regression testing |
| Classification | Automated regression and controlled failure injection |
| Implementation repository | agricommerce-infrastructure |
| Test framework | Python unittest |
| Historical regression results | 21 tests passed |
| Historical validation result | Passed within the recorded scope |
| Continuous integration validation | Pending |
| Formal Phase 1 acceptance | Pending |

This report documents the governance automation regression
framework, previously observed test results, actual
development defects and preventive engineering controls.

The operational failure simulations use controlled test
dependencies rather than deliberately disrupting the
live GitHub service.

## 2. Executive summary

The AgriCommerce governance automation framework contains
permanent regression tests for repository ruleset
validation, controlled configuration reconciliation
and multi-repository compliance auditing.

The test suite contains thirteen ruleset automation
tests and eight audit automation tests.

The tests exercise the actual Bash automation while
using controlled replacements for selected external
dependencies.

Positive and negative scenarios verify configuration
comparison, write authorization, idempotency,
operational failures and aggregate audit behaviour.

During development, direct executable testing exposed
invalid executable headers across three governance scripts.

The defects were corrected and regression coverage
was strengthened to detect recurrence.

All 21 regression tests subsequently passed.

## 3. Engineering objectives

### GOV-006 — Operational failure injection

- Verify predictable behaviour under dependency failures.
- Detect invalid or unsupported operational inputs.
- Prevent unauthorized configuration writes.
- Distinguish policy drift from operational errors.
- Verify post-change configuration validation.
- Continue auditing after individual repository failures.

### GOV-007 — Automated regression testing

- Maintain reproducible automated tests.
- Validate actual automation scripts.
- Verify expected successful and unsuccessful outcomes.
- Detect previously resolved execution defects.
- Prevent avoidable regression during future changes.
- Establish the foundation for automated CI quality gates.

## 4. Implementation inventory

| Component | Responsibility |
|---|---|
| validate-ruleset.sh | Read-only governance validation |
| apply-ruleset.sh | Planning, creation and explicit reconciliation |
| audit-repositories.sh | Aggregate repository compliance auditing |
| protect-main.json | Approved desired governance policy |
| test_ruleset_automation.py | Ruleset automation regression testing |
| test_audit_automation.py | Audit automation regression testing |
| .gitattributes | Repository file normalization |

Test implementation locations:

    tests/governance/test_ruleset_automation.py

    tests/governance/test_audit_automation.py

Automation implementation directory:

    governance/github/scripts/

## 5. Regression testing architecture

```mermaid
flowchart TD
    A[Python unittest runner]
    A --> B[Ruleset regression tests]
    A --> C[Audit regression tests]

    B --> D[Temporary test workspace]
    C --> D

    D --> E[Actual governance automation scripts]
    D --> F[Controlled mock dependencies]

    E --> F

    F --> G[Controlled responses and state]
    E --> H[Observed command results]

    G --> I[Expected behaviour assertions]
    H --> I

    I --> J{Assertions satisfied?}

    J -->|Yes| K[Test passed]
    J -->|No| L[Test failed]

    classDef passed fill:#15803d,color:#ffffff
    classDef failed fill:#dc2626,color:#ffffff

    class K passed
    class L failed
```

The tests use temporary workspaces and controlled
dependencies to evaluate the actual automation scripts.

Selected external operations are simulated so that
test outcomes can be reproduced without intentionally
modifying live repository governance.

This dependency isolation is not equivalent to
operating-system-level network isolation.

## 6. Ruleset regression coverage

The ruleset automation suite contains 13 test methods.

The following table summarizes the covered engineering
behaviours. The descriptions are coverage summaries,
not verbatim Python test method names.

| Coverage area | Expected behaviour |
|---|---|
| Compliant policy validation | Return successful compliance result |
| Missing ruleset detection | Report missing configuration |
| Configuration drift | Detect desired and actual differences |
| Default planning | Inspect without remote modification |
| Update planning | Identify a required update without applying it |
| Ordinary apply protection | Block updates to differing existing rulesets |
| Creation and repeat execution | Create missing state and avoid duplicate creation |
| Reconciliation and repeat execution | Restore desired state and return NOOP when compliant |
| API discovery failure | Report operational failure |
| API detail retrieval failure | Report operational failure |
| API write failure | Report failure without claiming successful reconciliation |
| Post-change verification failure | Reject unverified resulting state |
| Invalid inputs and repository scope | Reject unsupported operations |

These tests verify expected exit codes and selected
state changes and API interactions through controlled
test dependencies.

The mock API does not reproduce every behaviour of
the external GitHub service.

## 7. Audit regression coverage

The audit automation suite contains eight test methods.

| Coverage area | Expected behaviour |
|---|---|
| All repositories compliant | Report compliance and exit 0 |
| Configuration drift | Report non-compliance and exit 1 |
| Operational error | Report error and exit 2 |
| Mixed drift and operational errors | Give operational errors precedence |
| Unexpected validator exit code | Classify as an operational error |
| Invalid command arguments | Reject unsupported invocation |
| Missing validator | Reject missing execution dependency |
| Non-executable validator | Reject invalid execution dependency |

The audit tests also verify repository iteration
and selected aggregate reporting behaviour.

A failure in one repository must not prevent the
remaining repositories from being evaluated.

## 8. Operational failure classification

The governance validator distinguishes compliance
from policy differences and operational failures.

| Exit code | Validation meaning |
|---|---|
| 0 | Desired and actual policy are equivalent |
| 1 | Non-compliance or configuration drift |
| 2 | Operational or input validation error |

The application utility distinguishes successful
operations from blocked updates and operational errors.

| Exit code | Application meaning |
|---|---|
| 0 | Successful plan, authorized operation or NOOP |
| 1 | Existing drift blocks ordinary apply |
| 2 | Operational, verification or input error |

A non-zero exit code may represent a successful
negative test when it matches the expected result.

## 9. Isolated audit failure scenarios

Five isolated audit scenarios were previously
executed using controlled validator responses.

| Scenario | Compliant | Drift | Errors | Expected exit | Observed exit |
|---|---:|---:|---:|---:|---:|
| All compliant | 4 | 0 | 0 | 0 | 0 |
| Configuration drift | 3 | 1 | 0 | 1 | 1 |
| Operational error | 3 | 0 | 1 | 2 | 2 |
| Mixed failures | 2 | 1 | 1 | 2 | 2 |
| Unexpected validator exit | 3 | 0 | 1 | 2 | 2 |

All five scenarios produced the expected aggregate
results.

These were isolated failure simulations, not five
observed live GitHub outages.

The subsequent permanent regression tests incorporated
coverage for these operational behaviours.

## 10. Actual development incident

Incident reference:

[GOV-007-INC-001 — Executable format failure](../../incidents/GOV-007-INC-001.md)

During development, the audit regression suite
reported eight execution errors.

The reported error included:

    OSError: [Errno 8] Exec format error

The underlying defect was a leading blank line
before the executable interpreter declaration.

This issue affected three governance automation
scripts.

The affected scripts contained a newline byte
before the expected shebang.

| Condition | First two bytes |
|---|---|
| Defective executable header | 0a 23 |
| Corrected executable header | 23 21 |

The corrected scripts begin with:

    #!/usr/bin/env bash

The issue was an actual development and testing
incident rather than a controlled live production
failure.

No customer-facing production outage was observed.

## 11. Test design weakness

The original ruleset test helper invoked Bash
explicitly before executing the script.

    ["bash", str(script), *arguments]

This execution method could conceal an invalid
executable header.

The test helper was subsequently changed to invoke
the script directly.

    [str(script), *arguments]

Direct execution exercises the executable loading
behaviour required by automation callers.

The test design was therefore improved in addition
to correcting the original source files.

## 12. Corrective and preventive controls

| Control | Recorded status |
|---|---|
| Remove leading blank lines from three scripts | Implemented |
| Verify executable file headers | Validated |
| Verify executable permissions | Validated |
| Verify Bash syntax | Validated |
| Execute scripts directly through subprocess | Validated |
| Strengthen permanent regression tests | Implemented |
| Introduce repository LF normalization | Implemented and validated |
| Automate executable header checks in CI | Pending |
| Enforce mandatory CI merge checks | Pending |

The line-ending normalization policy complements
executable header validation.

It does not independently prevent leading blank
lines or enforce executable permissions.

## 13. Controlled recurrence validation

After correcting the executable format defect,
a temporary copy of the automation and regression
tests was created.

A leading newline was deliberately introduced
into the copied validator script.

The corresponding regression test was executed
against the defective copy.

The test detected the original executable format
failure and returned a non-zero exit status.

The controlled exercise itself passed because the
expected defect was detected.

The original automation source was not intentionally
modified during the recurrence exercise.

A subsequent execution of the original regression
suite confirmed successful recovery.

```mermaid
flowchart TD
    A[Corrected automation]
    A --> B[Create temporary test copy]
    B --> C[Introduce leading newline]
    C --> D[Execute regression test]
    D --> E{Original defect detected?}

    E -->|No| F[Regression protection insufficient]
    E -->|Yes| G[Expected negative result]

    G --> H[Revalidate original implementation]
    H --> I[All 21 regression tests passed]

    classDef success fill:#15803d,color:#ffffff
    classDef failure fill:#dc2626,color:#ffffff

    class G,I success
    class F failure
```

The recurrence exercise demonstrated that the
improved test design detects the specific historical
execution defect.

It does not guarantee detection of every possible
executable file defect.

## 14. Historical regression results

The previously captured local regression execution
recorded the following results.

| Metric | Observed result |
|---|---|
| Ruleset regression tests | 13 passed |
| Audit regression tests | 8 passed |
| Combined regression tests | 21 passed |
| Failed tests | 0 |
| Execution errors | 0 |
| Recorded test duration | 2.694 seconds |
| Validation exit code | 0 |

Historical unittest summary:

    Ran 21 tests in 2.694s

    OK

The original private regression output did not
contain embedded execution timestamps or source
revision metadata.

The historical duration is an observed test result,
not a performance service-level objective.

## 15. Fresh regression evidence

A separate regression execution was performed during
preparation of this evidence report.

| Property | Recorded result |
|---|---|
| Execution date | REPLACE_EXECUTION_DATE |
| Infrastructure source revision | d13daa46e5fe05a2de4145bc8130cc498d0ea621 |
| Git branch | feat/repository-governance |
| Initial working tree | Clean |
| Ruleset regression tests | 13 passed |
| Audit regression tests | 8 passed |
| Combined regression tests | 21 passed |
| Test duration | REPLACE_TEST_DURATION seconds |
| Validation exit code | 0 |
| Evidence capture exit code | 0 |

These observations apply to the fresh execution
rather than the original historical test run.

The raw execution evidence is retained separately
and is not automatically published.

## 16. Regression reproduction procedure

Execute the regression suite from the infrastructure
repository root using:

```bash
PYTHONDONTWRITEBYTECODE=1 \
python3 -m unittest discover \
    -s tests/governance \
    -p 'test_*.py' \
    -v
```

Expected result for the recorded implementation:

- Twenty-one tests executed.
- All required tests pass.
- No unexpected test failures or execution errors.
- Validation exit code 0.

Future implementation changes may introduce
additional test methods.

The regression acceptance baseline must be updated
when the approved test inventory changes.

## 17. Consolidated acceptance results

| Validation ID | Engineering assertion | Status |
|---|---|---|
| VAL-001 | Ruleset automation regression coverage established | Passed |
| VAL-002 | Audit automation regression coverage established | Passed |
| VAL-003 | Controlled API failure handling validated | Passed |
| VAL-004 | Unauthorized write scope rejected | Passed |
| VAL-005 | Post-change verification failure detected | Passed |
| VAL-006 | Audit operational error precedence validated | Passed |
| VAL-007 | Five isolated audit scenarios validated | Passed |
| VAL-008 | Executable format defect remediated | Passed |
| VAL-009 | Direct subprocess execution validated | Passed |
| VAL-010 | Controlled defect recurrence detected | Passed |
| VAL-011 | Historical combined regression suite passed | Passed |
| VAL-012 | Fresh regression suite and evidence capture passed | Passed |

These are engineering acceptance assertions derived
from the recorded validation activities.

They are not twelve additional independent
automated test methods.

## 18. Related operational incident

The isolated audit testing exercise also encountered
a working-directory failure.

The incident occurred because a relative source path
was evaluated from an incorrect repository directory.

The execution context was corrected and the isolated
audit scenarios subsequently passed.

Related incident:

[GOV-008-INC-001 — Working-directory failure](../../incidents/GOV-008-INC-001.md)

Reusable execution-context validation remains an
important preventive engineering control.

## 19. Continuous integration readiness

The permanent regression suite provides the
foundation for future CI validation.

Planned CI controls include:

- Clean GitHub-hosted execution environment.
- Minimal workflow token permissions.
- Executable header and permission validation.
- Bash syntax validation.
- Governance JSON syntax validation.
- Automated regression execution.
- Successful and unsuccessful workflow validation.
- Mandatory merge quality gates.

Local regression success does not establish that
GitHub Actions execution or mandatory merge
enforcement has been validated.

These requirements remain tracked under GOV-009
and GOV-010.

## 20. Implementation traceability

| Commit | Engineering deliverable |
|---|---|
| e2f3546 | Read-only governance validation |
| 397036c | Controlled reconciliation |
| ead59e5 | Ruleset automation regression tests |
| e92ae46 | Multi-repository audit automation |
| dbac2fe | Permanent audit regression coverage |
| 6819171 | Systematic executable header remediation |
| 98f69cf | Direct execution regression protection |
| d13daa4 | Repository line-ending normalization |

Implementation repository:

https://github.com/Oluadepe/agricommerce-infrastructure

Implementation pull request:

https://github.com/Oluadepe/agricommerce-infrastructure/pull/1

Related engineering documentation:

- [Master Engineering Acceptance Tracker](../../acceptance/MASTER-ACCEPTANCE-TRACKER.md)
- [Phase 1 Engineering Acceptance Tracker](../../acceptance/PHASE-01-ACCEPTANCE.md)
- [Live governance drift and reconciliation evidence](GOV-004-drift-reconciliation.md)

## 21. Evidence provenance and limitations

The original regression and incident observations
are historical results.

The fresh regression execution establishes a
separate reproducibility checkpoint.

The following limitations apply:

- Mocked API responses do not reproduce every external service behaviour.
- The test suite does not establish complete network isolation.
- Successful tests do not establish exhaustive code-path coverage.
- No formal code coverage percentage has been measured.
- Concurrent governance modification is not comprehensively tested.
- Live API outage resilience has not been independently demonstrated.
- CI execution and mandatory merge enforcement remain outstanding.
- Independent human engineering review has not been performed.

The 21 passed tests represent the recorded test
inventory, not proof of defect-free automation.

## 22. Engineering lessons learned

1. Validate actual execution behaviour rather than
   only source syntax.

2. Test both expected successful outcomes and
   expected failures.

3. Use controlled dependencies to make operational
   failures reproducible.

4. Distinguish configuration drift from operational
   failures.

5. Verify resulting state after authorized writes.

6. Convert discovered defects into permanent
   regression coverage.

7. Record exact implementation revisions and
   execution context with evidence.

8. Separate local testing success from CI and
   production readiness.

## 23. Engineering acceptance decision

| Requirement | Decision |
|---|---|
| GOV-006 — Operational failure injection | Passed within isolated test scope |
| GOV-007 — Permanent regression testing | Passed locally |
| Executable format incident recovery | Verified |
| Controlled defect recurrence | Detected |
| Continuous integration | Pending |
| Mandatory merge enforcement | Pending |
| Formal Phase 1 acceptance | Pending |

The recorded regression activities demonstrate
the required local automation validation and
failure-handling behaviour.

Supporting evidence remains subject to publication
review.

No claim of complete production readiness or
exhaustive automation reliability is made.
