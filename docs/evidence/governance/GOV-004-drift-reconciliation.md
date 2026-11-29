
# GOV-004 and GOV-005 — Live Governance Drift Detection and Reconciliation

## AgriCommerce Platform Engineering Evidence

## 1. Evidence metadata

| Property | Details |
|---|---|
| Primary evidence ID | GOV-004 |
| Related engineering requirement | GOV-005 |
| Engineering phase | PH-01 |
| Exercise date | 2026-11-26 |
| Report baseline | 2026-11-29 |
| Environment | Live GitHub repository governance |
| Classification | Controlled configuration drift exercise |
| Target repository | agricommerce-gitops |
| Managed ruleset | protect-main |
| Ruleset ID | 28183155 |
| Validation result | Passed within the recorded scope |
| Configuration restoration | Verified |
| Idempotency validation | Passed |
| Customer-facing production impact | None observed |
| Evidence provenance | Historical terminal observations and implementation references |

This report documents previously executed live
governance validation.

It does not represent a newly executed configuration
change or a customer-facing production incident.

## 2. Executive summary

A controlled configuration drift exercise was
conducted against the AgriCommerce GitOps
repository's live GitHub governance ruleset.

The approved governance policy was maintained
in the infrastructure repository.

The exercise temporarily removed one permitted
pull request merge method from the actual
repository ruleset.

The governance validation utility detected
the configuration difference.

Read-only planning identified the required
reconciliation operation without modifying
the remote configuration.

Ordinary apply refused to overwrite the
existing differing ruleset.

Explicit reconciliation restored the approved
desired state.

An independent read-only validation confirmed
that the repository was compliant again.

Repeated reconciliation produced a NOOP
result and preserved the existing ruleset
identifier and recorded update timestamp.

The exercise demonstrated controlled
configuration management, drift detection,
explicit reconciliation and idempotency.

## 3. Engineering objectives

### GOV-004 — Configuration drift detection

- Maintain an approved version-controlled policy.
- Retrieve the actual live governance configuration.
- Normalize desired and actual configuration.
- Detect a controlled configuration difference.
- Report the configuration difference.
- Return the documented validation exit code.
- Avoid modifying remote configuration during validation.

### GOV-005 — Reconciliation and idempotency

- Preview required configuration changes.
- Prevent unintended updates to existing rulesets.
- Require explicit authorization for reconciliation.
- Restore the approved desired configuration.
- Independently verify the resulting configuration.
- Avoid repeated updates when already compliant.
- Preserve the existing ruleset identity.

## 4. Implementation components

| Component | Responsibility |
|---|---|
| protect-main.json | Version-controlled desired governance policy |
| validate-ruleset.sh | Read-only compliance validation |
| apply-ruleset.sh | Planning, creation and explicit reconciliation |
| GitHub CLI | Authenticated GitHub API interaction |
| Python | JSON normalization and supporting validation |
| diff | Desired and actual configuration comparison |
| GitHub Ruleset API | Retrieval and modification of remote governance state |

Implementation locations:

    governance/github/policies/protect-main.json

    governance/github/scripts/validate-ruleset.sh

    governance/github/scripts/apply-ruleset.sh

All three components are maintained in the
agricommerce-infrastructure repository.

## 5. Governance architecture

```mermaid
flowchart TD
    A[Version-controlled desired policy]
    B[Live GitHub repository ruleset]

    A --> C[Normalize desired configuration]
    B --> D[Normalize actual configuration]

    C --> E[Compare configurations]
    D --> E

    E --> F{Configurations equivalent?}

    F -->|Yes| G[Compliant or NOOP]
    F -->|No| H[Configuration drift detected]

    H --> I[Read-only change plan]
    I --> J{Explicit reconciliation authorized?}

    J -->|No| K[Do not modify existing ruleset]
    J -->|Yes| L[Update existing ruleset]

    L --> M[Retrieve resulting remote configuration]
    M --> N{Desired state restored?}

    N -->|Yes| O[Reconciliation verified]
    N -->|No| P[Report operational failure]

    classDef success fill:#15803d,color:#ffffff
    classDef warning fill:#b45309,color:#ffffff
    classDef failure fill:#dc2626,color:#ffffff

    class G,O success
    class H,K warning
    class P failure
```

The diagram describes the operational
relationship between policy validation,
planning and explicit reconciliation.

## 6. Preconditions and safety controls

The exercise was conducted against an
existing project-owned repository.

The following controls were established:

- The target repository was identified explicitly.
- The existing ruleset identifier was recorded.
- The original policy was preserved in a temporary backup.
- The initial configuration was validated.
- The approved desired policy was not modified.
- Only one merge-method setting was changed.
- Ruleset enforcement remained active.
- Existing bypass configuration remained unchanged.
- The direct-update protections were preserved.
- Reconciliation required explicit operator authorization.
- The resulting remote state was independently validated.

The exercise did not deliberately disable
branch protection or introduce bypass actors.

The original temporary backup must not be
published without appropriate review.

## 7. Initial governance baseline

| Property | Observed baseline |
|---|---|
| Repository | agricommerce-gitops |
| Ruleset ID | 28183155 |
| Ruleset name | protect-main |
| Enforcement | Active |
| Configured bypass actors | None |
| Permitted merge methods | merge, squash, rebase |
| Desired versus actual comparison | Equivalent |
| Initial validation | Compliant |

The original policy was retrieved from the
GitHub API and compared with the approved
desired policy.

The normalized comparison returned exit
code 0.

This established the compliant starting
condition for the exercise.

## 8. Controlled configuration drift

### 8.1 Drift design

The exercise temporarily removed the rebase
merge method from the actual GitOps
repository ruleset.

The approved policy remained unchanged.

The controlled difference is represented
below as a conceptual configuration diff.

```diff
  "allowed_merge_methods": [
    "merge",
-   "squash",
-   "rebase"
+   "squash"
  ]
```

This excerpt illustrates the semantic
configuration change. It is not a verbatim
export of the complete GitHub API response.

### 8.2 Expected outcome

The actual ruleset should differ from the
approved desired configuration.

The governance validator should detect
the difference and return exit code 1.

### 8.3 Observed outcome

The GitHub ruleset was updated on:

    2026-11-26T20:21:46.419+01:00

The ruleset retained identifier:

    28183155

The actual permitted merge methods became:

    merge
    squash

The desired merge methods remained:

    merge
    squash
    rebase

A subsequent retrieval confirmed that
the controlled remote configuration
matched the intended drift configuration.

Ruleset enforcement remained active and
the configured bypass actor list remained
empty.

## 9. GOV-004 — Live drift detection

The read-only governance validator was
executed against the GitOps repository
after the controlled drift was introduced.

| Acceptance criterion | Expected | Observed |
|---|---|---|
| Ruleset discovery | Existing ruleset located | Passed |
| Actual configuration retrieval | Successful | Passed |
| Desired policy preserved | Unchanged | Passed |
| Configuration comparison | Difference detected | Passed |
| Validation exit code | 1 | 1 |
| Remote configuration modification | None required | Passed |

The validator identified the difference
between the approved merge-method inventory
and the actual remote configuration.

Validation exit code:

    1

The result established that the automation
could detect a real configuration difference
using the live GitHub API.

A non-zero validation result was expected
during this controlled exercise.

## 10. Read-only planning validation

The governance application utility was
executed in planning mode.

The required operation was identified as:

    UPDATE

The planning operation returned exit code 0.

No reconciliation was authorized during
the planning operation.

An independent retrieval of the remote
configuration confirmed that the controlled
drift remained present.

The actual merge-method inventory was still:

    merge
    squash

This demonstrated that the planning
operation reported the required update
without applying it.

## 11. Ordinary apply protection

The governance application utility was
executed using ordinary apply mode.

The utility identified the existing
configuration difference but refused
to update the existing ruleset.

| Property | Observed result |
|---|---|
| Existing ruleset | Found |
| Required operation | UPDATE |
| Update authorization | Not granted |
| Operation result | Blocked |
| Exit code | 1 |
| Remote drift state | Preserved |

The remote configuration was retrieved
again after the blocked operation.

The normalized remote policy still
matched the controlled drift policy.

The exercise demonstrated that ordinary
apply could not silently overwrite an
existing differing ruleset through this
automation path.

## 12. GOV-005 — Explicit reconciliation

The governance application utility was
executed with explicit reconciliation
authorization.

The utility updated the existing ruleset
rather than creating a replacement
ruleset.

The desired configuration was restored.

| Property | Observed result |
|---|---|
| Reconciliation action | UPDATE |
| Ruleset ID before | 28183155 |
| Ruleset ID after | 28183155 |
| Desired configuration restored | Yes |
| Post-change verification | Passed |
| Reconciliation exit code | 0 |

The recorded ruleset update timestamp
after successful reconciliation was:

    2026-11-26T20:40:52.594+01:00

The actual permitted merge methods were
restored to:

    merge
    squash
    rebase

The ruleset remained active and retained
its original configured bypass state.

## 13. Independent post-reconciliation validation

The separate read-only validator was
executed after reconciliation.

| Validation | Result |
|---|---|
| Existing ruleset discovered | Passed |
| Actual configuration retrieved | Passed |
| Desired configuration comparison | Equivalent |
| Configuration drift | None detected |
| Validation exit code | 0 |

This validation provided an additional
check separate from the reconciliation
utility's own post-change verification.

The approved desired state was confirmed
through a separate validation operation.

This was an independent validation command,
not an independent human engineering review.

## 14. Idempotency validation

The explicit reconciliation operation
was repeated after the desired state
had been restored.

The required action was identified as:

    NOOP

The recorded result was:

| Property | Before repeated reconciliation | After repeated reconciliation |
|---|---|---|
| Ruleset ID | 28183155 | 28183155 |
| Enforcement | Active | Active |
| Permitted merge methods | merge, squash, rebase | merge, squash, rebase |
| Updated timestamp | 2026-11-26T20:40:52.594+01:00 | 2026-11-26T20:40:52.594+01:00 |

The repeated reconciliation returned
exit code 0.

The unchanged identifier and timestamp
support the observed NOOP behaviour.

The exercise did not independently
capture a complete network-level trace
of every API request.

## 15. Operational lifecycle and exit codes

```mermaid
flowchart TD
    A[Compliant baseline]
    A --> B[Controlled drift]
    B --> C[Validator exit 1]
    C --> D[Plan UPDATE exit 0]
    D --> E[Apply blocked exit 1]
    E --> F[Explicit reconcile exit 0]
    F --> G[Independent validator exit 0]
    G --> H[Repeated reconcile NOOP]

    classDef compliant fill:#15803d,color:#ffffff
    classDef drift fill:#b45309,color:#ffffff

    class A,F,G,H compliant
    class B,C,D,E drift
```

The controlled exercise deliberately
included non-zero command exit codes.

Those exit codes represented successful
detection and protection behaviour
when they matched the expected contract.

### Validator exit-code contract

| Exit code | Meaning |
|---|---|
| 0 | Desired and actual policy are equivalent |
| 1 | Governance non-compliance or detected drift |
| 2 | Operational or input validation error |

### Application utility exit-code contract

| Exit code | Meaning |
|---|---|
| 0 | Successful plan, authorized operation or NOOP |
| 1 | Existing drift blocks ordinary apply |
| 2 | Operational, verification or input error |

The meaning of an exit code depends
on the command and scenario being
executed.

## 16. Consolidated acceptance results

| Validation ID | Validation activity | Expected result | Observed result | Status |
|---|---|---|---|---|
| VAL-001 | Initial policy comparison | Equivalent | Equivalent | Passed |
| VAL-002 | Controlled drift introduction | One merge method removed | Rebase removed | Passed |
| VAL-003 | Live drift detection | Exit 1 | Exit 1 | Passed |
| VAL-004 | Read-only planning | UPDATE, exit 0 | UPDATE, exit 0 | Passed |
| VAL-005 | Planning state preservation | Drift remains | Drift remains | Passed |
| VAL-006 | Ordinary apply protection | Blocked, exit 1 | Blocked, exit 1 | Passed |
| VAL-007 | Blocked apply state preservation | Drift remains | Drift remains | Passed |
| VAL-008 | Explicit reconciliation | UPDATE, exit 0 | UPDATE, exit 0 | Passed |
| VAL-009 | Independent compliance validation | Exit 0 | Exit 0 | Passed |
| VAL-010 | Repeated reconciliation | NOOP, exit 0 | NOOP, exit 0 | Passed |
| VAL-011 | Ruleset identity preservation | Unchanged | Unchanged | Passed |
| VAL-012 | NOOP timestamp preservation | Unchanged | Unchanged | Passed |

All twelve recorded acceptance assertions
were satisfied within the scope of the
historical exercise.

These assertions are derived from the
observed operational exercise. They do
not represent twelve independently
executed automated regression tests.

## 17. Subsequent live governance audit

A subsequent live governance audit was
captured on:

    2026-11-28T04:01:33+01:00

The recorded infrastructure source
revision was:

    d13daa46e5fe05a2de4145bc8130cc498d0ea621

Summary of the observed audit result:

```text
Total repositories: 4
Compliant repositories: 4
Non-compliant repositories: 0
Operational errors: 0
Validation exit code: 0
```

The preceding excerpt is a summary of the
recorded results, not a verbatim transcript.

The audit confirmed that all four
managed repositories conformed to the
selected governance policy at the
recorded execution time.

This audit occurred after the original
drift and reconciliation exercise.

It must not be represented as evidence
captured during the original exercise.

## 18. Evidence provenance and limitations

This report summarizes previously observed
terminal results and implementation history.

The complete original drift execution
transcript is not bundled with this report.

The exact checked-out source revision
for every original live drift operation
was not independently captured.

Implementation commit references identify
the corresponding automation history.
They do not establish the exact source
revision of every historical command.

The following limitations apply:

- Validation covers the selected repository-level ruleset.
- Other effective GitHub governance controls are not comprehensively evaluated.
- Array ordering is preserved during configuration normalization.
- Concurrent administrative modifications are not transactionally protected.
- Full network-level API request tracing was not performed.
- The original temporary backup cleanup was not independently verified.
- Continuous drift monitoring was not implemented as part of this exercise.
- Mandatory CI status-check enforcement remains outstanding.
- The subsequent audit represents a point-in-time compliance result.

No exact reconciliation execution duration
or continuous compliance guarantee is
claimed.

## 19. Revalidation strategy

The approved configuration can be checked
again using the read-only governance
validator.

From the infrastructure repository root:

```bash
./governance/github/scripts/validate-ruleset.sh \
    Oluadepe/agricommerce-gitops
```

The expected result is exit code 0,
provided that the approved policy and
actual remote governance configuration
remain equivalent.

This command requires appropriate
GitHub authentication and read access.

A separate live drift injection must
not be performed without:

1. Explicit operator authorization.
2. Target repository and ruleset verification.
3. Current policy backup.
4. Baseline compliance validation.
5. A clearly bounded configuration change.
6. Defined recovery and stop conditions.
7. Independent post-change verification.
8. Secure evidence collection.

Historical documentation alone does not
require repeating the live configuration
mutation.

## 20. Engineering lessons learned

1. Version-controlled desired configuration
   provides a baseline for detecting drift.

2. Read-only validation and configuration
   reconciliation have different operational
   responsibilities.

3. Planning should not silently modify
   existing infrastructure or governance
   configuration.

4. Explicit authorization reduces the risk
   of unintended configuration updates.

5. A successful modification request does
   not eliminate the need to verify the
   resulting remote state.

6. Idempotency must be demonstrated through
   repeated execution.

7. Expected negative outcomes are important
   engineering acceptance criteria.

8. Historical evidence must distinguish
   verified observations from assumptions.

9. Policy evolution must account for newly
   introduced repository-specific controls.

10. Automation must not reconcile outdated
    desired configuration over newly
    approved governance protections.

## 21. Implementation traceability

| Commit | Responsibility |
|---|---|
| d231d98 | Version-controlled governance policy |
| e2f3546 | Read-only ruleset validation |
| 397036c | Controlled application and reconciliation |
| e92ae46 | Multi-repository governance auditing |
| d13daa4 | Repository normalization and subsequent audit baseline |

Implementation repository:

https://github.com/Oluadepe/agricommerce-infrastructure

Implementation pull request:

https://github.com/Oluadepe/agricommerce-infrastructure/pull/1

Related engineering documentation:

- [Master Engineering Acceptance Tracker](../../acceptance/MASTER-ACCEPTANCE-TRACKER.md)
- [Phase 1 Engineering Acceptance Tracker](../../acceptance/PHASE-01-ACCEPTANCE.md)
- [Branch protection evidence](GOV-001-branch-protection.md)
- [Engineering Incident Register](../../incidents/README.md)

## 22. Engineering acceptance decision

| Engineering requirement | Decision |
|---|---|
| GOV-004 — Configuration drift detection | Passed |
| GOV-005 — Controlled reconciliation and idempotency | Passed |
| Desired policy restoration | Verified |
| Subsequent multi-repository compliance | Verified |
| Supporting evidence review | Pending publication review |
| Formal Phase 1 acceptance | Pending |

The historical live exercise demonstrated
the required governance drift detection,
controlled reconciliation and idempotency
behaviour.

Acceptance is limited to the documented
configuration, execution environment
and validation scope.

Future policy changes must trigger
appropriate revalidation.

No claim of complete production readiness
or comprehensive repository security
compliance is made.
