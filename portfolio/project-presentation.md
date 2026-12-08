# Architecture presentation

1. Introduce hr coordinators, payroll accountants and reviewers and the workflow issue. A salary or attendance correction can silently change a payroll run that employees already received.
2. Show the workflow: Freeze effective inputs → Calculate gross, adjustments and net → Review and approve → Issue payslips and record later corrections separately.
3. Walk through [the component boundary](../docs/system-architecture.md) and [the data model](../docs/database-design.md).
4. Discuss the main trade-off. A deterministic calculation model supports recomputation for audit, but approval freezes the employee-facing value. Jurisdiction-specific statutory rules require confirmation.
5. Demonstrate a failure scenario: Pay-rule change arrives after approval.
6. Close with the current status and [roadmap](../docs/roadmap.md).
