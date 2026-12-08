# Database Design · HR & Payroll Management

## Reference relational model


```mermaid
erDiagram
    PAYROLL_RUN ||--o{ EMPLOYEE_SNAPSHOT : relates_to
    PAYROLL_RUN ||--o{ PAYROLL_LINE : relates_to
    PAYROLL_RUN ||--o{ PAYSLIP_ISSUE : relates_to
    PAYROLL_RUN {
        uuid id PK
        string tenant_id
        string pay_group
        string period
        string status
    }
    EMPLOYEE_SNAPSHOT {
        uuid id PK
        string payroll_run_id
        string employee_id
        int salary_version
        int attendance_version
    }
    PAYROLL_LINE {
        uuid id PK
        string payroll_run_id
        string employee_id
        string component
        int amount_paisa
    }
    PAYSLIP_ISSUE {
        uuid id PK
        string payroll_run_id
        string employee_id
        int issue_version
        string issued_at
    }
```

| Table | Primary key | Domain fields |
| --- | --- | --- |
| `payroll_run` | `id` | tenant_id, pay_group, period, status |
| `employee_snapshot` | `id` | payroll_run_id, employee_id, salary_version, attendance_version |
| `payroll_line` | `id` | payroll_run_id, employee_id, component, amount_paisa |
| `payslip_issue` | `id` | payroll_run_id, employee_id, issue_version, issued_at |

**Constraints and indexes:** unique approved run for pay group and period except explicit adjustment; use employee and period index; snapshot immutable. Lock payroll input versions for approval and keep itemized computation with effective dates. Protect document downloads with authorization. Restrict salary exports and require approvals for correction runs.

Use a stable primary key for each row and foreign keys for the modeled parent relationships. Materialize foreign key columns from the child reference fields where the business association is direct. Canonical rule, period, device and deployment metadata may be independently owned in a full model. Prevent cross-tenant foreign references with scope-aware keys or equivalent constraints. Use staged additive migrations, backfill fixtures, validate constraints and deploy readers before removing any legacy fields.
