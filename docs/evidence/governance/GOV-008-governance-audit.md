
# GOV-008 — Multi-Repository Governance Auditing

## AgriCommerce Platform Engineering Evidence

## 1. Evidence metadata

| Property | Details |
|---|---|
| Evidence ID | GOV-008 |
| Engineering phase | PH-01 |
| Implementation repository | agricommerce-infrastructure |
| Classification | Centralized governance compliance auditing |
| Managed repositories | 4 |
| Historical offline scenarios | 5 passed |
| Historical audit regression tests | 8 passed |
| Historical live audit result | 4 compliant repositories |
| Formal Phase 1 acceptance | Pending |

This report documents centralized governance auditing,
isolated operational failure simulations and live GitHub
policy validation.

Historical execution results and fresh execution
evidence are recorded separately.

## 2. Executive summary

The AgriCommerce governance framework provides a
centralized audit utility for evaluating the selected
repository-level governance policy across four
project repositories.

The audit utility delegates individual policy
validation to the existing governance validator.

Individual results are classified as compliant,
non-compliant or operational errors.

The audit continues across individual repository
validation failures and reports an aggregate result.

Operational errors take precedence over detected
configuration drift in the aggregate exit-code contract.

The historical isolated audit exercises and permanent
regression tests validated these behaviours.

A subsequent live audit confirmed compliance across
all four managed repositories at its recorded
execution time.

## 3. Engineering objectives

- Maintain an explicit managed repository inventory.
- Reuse the existing read-only governance validator.
- Evaluate each managed repository.
- Distinguish policy drift from operational errors.
- Continue auditing after individual failures.
- Produce aggregate compliance summaries.
- Return a predictable aggregate exit code.
- Maintain reproducible regression coverage.
- Capture traceable live execution evidence.

## 4. Implementation inventory

| Component | Responsibility |
|---|---|
| audit-repositories.sh | Centralized repository iteration and aggregate reporting |
| validate-ruleset.sh | Individual repository governance validation |
| protect-main.json | Version-controlled desired policy |
| test_audit_automation.py | Permanent audit regression coverage |
| GitHub CLI | Authenticated API interaction |
| Python | Policy normalization and supporting test automation |

Implementation paths:

    governance/github/scripts/audit-repositories.sh

    governance/github/scripts/validate-ruleset.sh

    governance/github/policies/protect-main.json

    tests/governance/test_audit_automation.py

## 5. Managed repository inventory

| Repository | Recorded ruleset ID | Managed policy |
|---|---|---|
| Oluadepe/agricommerce-platform | 28087318 | protect-main |
| Oluadepe/agricommerce-app | 28108213 | protect-main |
| Oluadepe/agricommerce-infrastructure | 28139559 | protect-main |
| Oluadepe/agricommerce-gitops | 28183155 | protect-main |

The repository inventory is explicitly defined
by the current implementation.

The individual validator discovers the relevant
repository ruleset identifier dynamically.

The recorded identifiers represent the previously
observed governance inventory.

## 6. Audit architecture

```mermaid
flowchart TD
    A[Centralized governance audit]
    A --> B[Managed repository inventory]

    B --> C[Platform repository]
    B --> D[Application repository]
    B --> E[Infrastructure repository]
    B --> F[GitOps repository]

    C --> G[Individual ruleset validator]
    D --> G
    E --> G
    F --> G

    H[Approved governance policy] --> G
    I[GitHub Ruleset API] --> G

    G --> J[Classify individual results]

    J --> K[Compliant]
    J --> L[Configuration drift]
    J --> M[Operational error]

    K --> N[Aggregate audit report]
    L --> N
    M --> N

    N --> O[Aggregate exit code]

    classDef success fill:#15803d,color:#ffffff
    classDef warning fill:#b45309,color:#ffffff
    classDef failure fill:#dc2626,color:#ffffff

    class K success
    class L warning
    class M failure
```

The diagram describes the logical relationships
between components.

The repository branches in the diagram do not imply
concurrent execution. The current audit implementation
iterates through its repository inventory sequentially.

## 7. Operational result classification

### Individual validator results

| Exit code | Classification |
|---|---|
| 0 | Compliant |
| 1 | Non-compliant or configuration drift |
| 2 | Operational or input validation error |
| Other | Unexpected result |

### Aggregate audit results

| Exit code | Classification |
|---|---|
| 0 | All managed repositories compliant |
| 1 | Non-compliance detected without operational errors |
| 2 | One or more operational errors |

Unexpected individual validator exit codes are
classified as operational errors.

An operational error must not be interpreted
as proof of configuration compliance.

## 8. Aggregate decision logic

```mermaid
flowchart TD
    A[Start audit] --> B[Select next repository]
    B --> C[Execute validator]

    C --> D{Validator exit code}

    D -->|0| E[Increment compliant count]
    D -->|1| F[Increment drift count]
    D -->|2 or unexpected| G[Increment error count]

    E --> H{Repositories remaining?}
    F --> H
    G --> H

    H -->|Yes| B
    H -->|No| I[Generate aggregate report]

    I --> J{Operational errors present?}

    J -->|Yes| K[Exit 2]
    J -->|No| L{Configuration drift present?}

    L -->|Yes| M[Exit 1]
    L -->|No| N[Exit 0]

    classDef success fill:#15803d,color:#ffffff
    classDef warning fill:#b45309,color:#ffffff
    classDef failure fill:#dc2626,color:#ffffff

    class N success
    class M warning
    class K failure
```

Operational errors receive precedence because
the audit cannot establish compliance for every
repository when a validation operation fails.

## 9. Historical isolated audit exercises

Five isolated operational scenarios were
previously executed using controlled validator
responses.

| Scenario | Compliant | Drift | Errors | Expected exit | Observed exit |
|---|---:|---:|---:|---:|---:|
| All compliant | 4 | 0 | 0 | 0 | 0 |
| Configuration drift | 3 | 1 | 0 | 1 | 1 |
| Operational error | 3 | 0 | 1 | 2 | 2 |
| Mixed failures | 2 | 1 | 1 | 2 | 2 |
| Unexpected validator exit | 3 | 0 | 1 | 2 | 2 |

All five historical scenarios produced the
expected aggregate result.

Each scenario evaluated all four simulated
repository entries.

The exercises therefore represented twenty
simulated repository validation operations.

These results were obtained using controlled
test dependencies. They do not represent
twenty independent live GitHub API validations.

## 10. Permanent audit regression coverage

The permanent audit regression suite contains
eight test methods.

| Test method | Coverage |
|---|---|
| test_all_repositories_compliant | Successful aggregate compliance |
| test_configuration_drift | Non-compliance classification |
| test_operational_error | Operational failure classification |
| test_mixed_failures | Operational error precedence |
| test_unexpected_validator_exit_code | Unexpected result handling |
| test_invalid_arguments | Input validation |
| test_missing_validator | Missing execution dependency |
| test_non_executable_validator | Invalid executable dependency |

The combined governance regression suite
contains 21 tests.

The most recent recorded local regression
execution before this audit report passed
all 21 tests.

Regression execution timestamp:

    2026-11-29T22:23:54+01:00

Recorded duration:

    2.597 seconds

The supporting regression evidence report
documents the execution metadata and
associated integrity validation.

[GOV-007 — Governance regression testing](GOV-007-regression-testing.md)

## 11. Historical live governance audit

A live audit was captured on:

    2026-11-28T04:01:33+01:00

The recorded infrastructure source revision was:

    d13daa46e5fe05a2de4145bc8130cc498d0ea621

| Metric | Observed result |
|---|---:|
| Managed repositories | 4 |
| Compliant repositories | 4 |
| Non-compliant repositories | 0 |
| Operational errors | 0 |
| Validation exit code | 0 |

These are summarized historical results,
not a verbatim terminal transcript.

The historical audit established point-in-time
compliance with the selected repository-level
governance policy.

It did not establish continuous compliance or
comprehensive GitHub security coverage.

## 12. Related development incident

During the isolated audit testing exercise,
a relative source path was evaluated from
an incorrect repository working directory.

The initial exercise stopped because the
required source file could not be located.

After correcting the execution context,
all five isolated audit scenarios passed.

The incident demonstrated the importance
of explicit working-directory validation
and predictable path resolution.

Related incident:

[GOV-008-INC-001 — Working-directory failure](../../incidents/GOV-008-INC-001.md)

This was an actual development execution
failure, not a customer-facing production outage.

## 13. Audit reproduction procedure

Execute from the infrastructure repository root:

```bash
./governance/github/scripts/audit-repositories.sh
```

The command requires appropriate GitHub
authentication and repository read access.

Expected results depend on the actual
remote governance state at execution time.

A compliant result for the recorded
repository inventory contains:

- Four evaluated repositories.
- Four compliant repositories.
- Zero non-compliant repositories.
- Zero operational errors.
- Aggregate exit code 0.

An unexpected result must be investigated
before any reconciliation is authorized.

The audit does not authorize automatic
changes to remote governance rulesets.

## 14. Consolidated acceptance results

| Validation ID | Engineering assertion | Status |
|---|---|---|
| VAL-001 | Managed repository inventory established | Passed |
| VAL-002 | Individual governance validator reused | Passed |
| VAL-003 | Compliant result classification validated | Passed |
| VAL-004 | Configuration drift classification validated | Passed |
| VAL-005 | Operational error classification validated | Passed |
| VAL-006 | Mixed failure precedence validated | Passed |
| VAL-007 | Unexpected validator result handled | Passed |
| VAL-008 | Five isolated audit scenarios validated | Passed |
| VAL-009 | Eight permanent audit regression tests established | Passed |
| VAL-010 | Historical live audit completed successfully | Passed |

These are engineering assertions derived from
recorded implementation and validation activities.

They do not represent ten additional automated
regression test methods.

## 15. Implementation traceability

| Commit | Engineering deliverable |
|---|---|
| d231d98 | Version-controlled governance policy |
| e2f3546 | Read-only governance validation |
| e92ae46 | Centralized governance audit implementation |
| dbac2fe | Permanent audit regression coverage |
| 6819171 | Executable header remediation |
| 98f69cf | Direct execution regression protection |
| d13daa4 | Recorded infrastructure validation baseline |

Implementation repository:

https://github.com/Oluadepe/agricommerce-infrastructure

Implementation pull request:

https://github.com/Oluadepe/agricommerce-infrastructure/pull/1

Related engineering documentation:

- [Master Engineering Acceptance Tracker](../../acceptance/MASTER-ACCEPTANCE-TRACKER.md)
- [Phase 1 Engineering Acceptance Tracker](../../acceptance/PHASE-01-ACCEPTANCE.md)
- [Branch protection evidence](GOV-001-branch-protection.md)
- [Live drift detection and reconciliation](GOV-004-drift-reconciliation.md)
- [Engineering Incident Register](../../incidents/README.md)

## 16. Evidence provenance and limitations

The historical isolated tests, permanent regression
suite and live audit executions are distinct
validation activities.

The current audit framework has the following
limitations:

- Repository inventory is explicitly configured.
- Validation covers the selected repository-level ruleset.
- Other effective security controls are not comprehensively evaluated.
- Repository validation is sequential.
- External GitHub API availability affects execution.
- Complete network isolation has not been established for regression tests.
- Continuous scheduled compliance monitoring remains outstanding.
- Live audit results represent point-in-time observations.
- Independent human engineering review remains outstanding.
- Mandatory CI merge enforcement remains outstanding.

The historical compliance result must not be
interpreted as a guarantee of current or
future compliance.

## 17. Engineering lessons learned

1. Separate individual validation from aggregate reporting.
2. Reuse established automation rather than duplicate logic.
3. Classify configuration drift separately from execution failures.
4. Continue evaluating remaining resources where appropriate.
5. Give operational uncertainty appropriate precedence.
6. Test successful and unsuccessful aggregate outcomes.
7. Validate the execution context before running automation.
8. Record exact source revisions and observed results.
9. Distinguish live validation from simulated failure scenarios.
10. Separate point-in-time compliance from continuous assurance.

## 18. Engineering acceptance decision

| Requirement | Decision |
|---|---|
| GOV-008 — Centralized audit implementation | Passed |
| Historical isolated audit scenarios | Passed |
| Permanent audit regression coverage | Passed |
| Historical live governance audit | Passed |
| Continuous compliance monitoring | Not implemented |
| Formal Phase 1 acceptance | Pending |

The historical validation activities demonstrate
centralized repository governance auditing within
the recorded implementation scope.

No claim of complete production readiness or
comprehensive repository security compliance
is made.

## 19. Fresh live audit execution

| Property | Recorded result |
|---|---|
| Execution date | 2026-11-30T18:34:14+01:00 |
| Infrastructure source revision | d13daa46e5fe05a2de4145bc8130cc498d0ea621 |
| Git branch | feat/repository-governance |
| Initial working tree | Clean |
| Total repositories | 4 |
| Compliant repositories | 4 |
| Non-compliant repositories | 0 |
| Operational errors | 0 |
| Validation exit code | 0 |
| Evidence capture exit code | 0 |
| Raw evidence SHA256 | d413aa2817ccad0aa86708a3e2d422bf2bb482ea00a5bc6e66f6ae352f919a52 |

The recorded live audit completed successfully.
All four managed repositories conformed to the
selected desired governance policy at execution time.

The raw execution evidence is retained privately.
The recorded digest identifies the captured log
used to generate these observations.
