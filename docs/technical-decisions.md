# Technical Decisions · HR & Payroll Management

## Decision record

**Workflow:** Freeze an approved payroll snapshot.

Bind each payroll run to approved rule versions and effective-dated salary and attendance inputs. Store immutable computation details. Pay corrections in an adjustment run. Protect payslips with employee ownership and keep salary values out of routine logs.

**Trade-off:** A deterministic calculation model supports recomputation for audit, but approval freezes the employee-facing value. Jurisdiction-specific statutory rules require confirmation.

**Technology:** PostgreSQL snapshots, deterministic computation, restricted document storage.

**Revisit trigger:** Reconsider the design when acceptance shows that it cannot approved amounts remain stable after an adjustment or schedule correction, or when measured throughput or regulatory requirements justify a different model.
