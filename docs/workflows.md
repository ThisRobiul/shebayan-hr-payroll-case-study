# Workflows · HR & Payroll Management

## Primary flow

1. Freeze effective inputs.
2. Calculate gross, adjustments and net.
3. Review and approve.
4. Issue payslips and record later corrections separately.

### Business process

```mermaid
flowchart TD
    S0["Freeze effective inputs"] --> S1
    S1["Calculate gross, adjustments and net"] --> S2
    S2["Review and approve"] --> S3
    S3["Issue payslips and record later corrections separately"]
```

### Request and retry

```mermaid
sequenceDiagram
    actor U as Payroll Approver
    participant A as Payroll calculation service
    participant S as Private payroll store
    U->>A: POST /v1/payroll-runs
    A->>S: Check scope, key and current state
    alt First valid write
        S-->>A: Commit and return APPROVED
    else Same key and payload
        S-->>A: Return recorded result
    else Version or payload conflict
        S-->>A: Reject update
    end
    A-->>U: Record, replay or conflict
```

### Domain lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Calculated
    Calculated --> Reviewed
    Reviewed --> Approved
    Approved --> Released
    Reviewed --> ReturnedForCorrection
    Released --> AdjustmentRecorded
```

Only approved snapshots release payslips. Corrections use an adjustment run and preserve the original payroll issue.
