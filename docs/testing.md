# Testing · HR & Payroll Management

## Proposed acceptance matrix

| Layer | Scenario | Expected outcome |
| --- | --- | --- |
| Unit | Apply domain rule at valid, minimum and invalid values | An approved payroll snapshot generates the same employee-facing totals even if salary records later change. |
| Integration | Pay-rule change arrives after approval | Denied. No protected state changes. |
| API | unique approved run for pay group and period except explicit adjustment; use employee and period index; snapshot immutable | Employee requests a colleague's payslip |
| UI | Navigate the primary flow at 390px with keyboard and visible feedback | Controls remain reachable and outcomes are announced. |
| E2E | Freeze effective inputs → Calculate gross, adjustments and net → Review and approve → Issue payslips and record later corrections separately | Closed payroll total does not mutate |
| Concurrency | Reject approval with missing input | The domain constraint remains true and the rejected operation leaves no partial state. |
| Recovery | Stop the worker after commit and replay after restart | Effects are retried without duplicate records. |
| UAT | Operator reviews final record and history | Business owner signs off against acceptance statement. |

### Domain checks

- Use salary change during pay period.
- Reject approval with missing input.
- Test rounding at boundaries.
- Deny access to another employee payslip.

### Evidence

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. The portfolio audit covers documentation and the portfolio website. The matrix above is a plan for product acceptance.
