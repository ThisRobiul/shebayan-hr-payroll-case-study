# System Architecture · HR & Payroll Management

## Component boundary


```mermaid
flowchart LR
    A["HR workspace"] --> B["Payroll calculation service"]
    B --> C["Private payroll store"]
    B --> D["Payslip job and access log"]
```

| Component | Ownership |
| --- | --- |
| HR workspace | Collects role-scoped inputs and presents the result. |
| Payroll calculation service | Authorizes the operation, validates state and coordinates the write. |
| Private payroll store | Owns transactions and canonical records for this case study. |
| Payslip job and access log | Receives scoped work or reads committed records, with independent retries when necessary. |

**Technology decision:** PostgreSQL snapshots, deterministic computation, restricted document storage.

**Write path:** Bind each payroll run to approved rule versions and effective-dated salary and attendance inputs. Store immutable computation details. Pay corrections in an adjustment run. Protect payslips with employee ownership and keep salary values out of routine logs.

**Scale:** Keep the authoritative domain store in one transaction boundary. Optimize read-heavy reporting with a scoped projection and add background capacity for external work when measured load warrants it.
