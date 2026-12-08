# Interview walkthrough

Open with the user handoff: HR preparer → approver → employee. Explain the consequence of failure using this scenario: A salary or attendance correction can silently change a payroll run that employees already received.

Describe how the service and datastore protect the primary write. Bind each payroll run to approved rule versions and effective-dated salary and attendance inputs. Store immutable computation details. Pay corrections in an adjustment run. Protect payslips with employee ownership and keep salary values out of routine logs.

Explain the trade-off. A deterministic calculation model supports recomputation for audit, but approval freezes the employee-facing value. Jurisdiction-specific statutory rules require confirmation.

Close with the acceptance criteria and the evidence boundary. An approved payroll snapshot generates the same employee-facing totals even if salary records later change. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.
