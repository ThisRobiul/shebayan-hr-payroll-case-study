# Requirements · HR & Payroll Management

## Functional requirements

| ID | Module | Primary role | Preconditions | Behaviour and acceptance |
| --- | --- | --- | --- | --- |
| HR-PAYROLL-01 | Employee records | Hr Preparer | Scope and state must be valid | Configure the scoped record; unauthorized or invalid transitions return an actionable error. |
| HR-PAYROLL-02 | Attendance and leave | Approver | Scope and state must be valid | Operate the scoped record; unauthorized or invalid transitions return an actionable error. |
| HR-PAYROLL-03 | Salary and deductions | Employee | Scope and state must be valid | Review the scoped record; unauthorized or invalid transitions return an actionable error. |
| HR-PAYROLL-04 | Approval and payslips | Employee | Scope and state must be valid | Control the scoped record; unauthorized or invalid transitions return an actionable error. |
| HR-PAYROLL-05 | Adjustments and reports | Employee | Scope and state must be valid | Reconcile the scoped record; unauthorized or invalid transitions return an actionable error. |

Primary operation requires a scoped actor, valid fields (`period`, `pay_group`, `rules_version`) and a valid state. The service shall reject an invalid payload, a stale version or missing permissions without committing business effects. Repeat the command with its original request key to retrieve its result where replay is supported.

### Feature acceptance scenarios

- Use salary change during pay period.
- Reject approval with missing input.
- Test rounding at boundaries.
- Deny access to another employee payslip.

### Scope inventory

- Employee Profiles
- Department Management
- Attendance Tracking
- Leave Management
- Shift Management
- Salary Structure
- Payroll Calculation
- Payslip Generation
- Employee Documents
- HR Reports
- Overtime Rules
- Payroll Approval
- Biometric Attendance Integration
- Employee Self-service
- Payroll Adjustments
- Audit History
- Payroll calculation accuracy
- Privacy
- Access control
- Payroll snapshots
- Approval workflows
- Audit logging

## Non-functional requirements

- **Performance:** Index the operator’s scoped search path and measure list and posting latency using a representative test fixture. Establish numeric budgets during discovery.
- **Reliability:** Persist domain writes atomically. Introduce a durable outbox for job delivery that crosses the transaction boundary.
- **Availability and recovery:** Carry out a staged backup restore and verify persisted records and authorization before approving production cutover.
- **Accessibility and localization:** Support keyboard-only navigation, accessible names and status announcements. Format locale-specific amounts and dates according to the operator’s configured locale.
- **Maintainability:** Keep domain transitions behind a service interface with targeted input contracts and versioned migrations.
- **Observability:** Record operation outcomes and latency with correlation IDs and alert on failed jobs or inconsistent projections. Apply purpose-specific retention.
