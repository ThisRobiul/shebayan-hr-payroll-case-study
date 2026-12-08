# Problem Statement · HR & Payroll Management

## Workflow constraint

A salary or attendance correction can silently change a payroll run that employees already received.

The key handoff is **HR preparer → approver → employee**. The system must preserve enough context after each transition for the next operator to validate what happened.

## Where failure matters

Wrong effective date, rejected approval, private data exposure, repeat export can affect authoritative records or operator trust. In a role play, ask users to perform a recovery scenario before approving the interaction design.

## Acceptance outcome

An approved payroll snapshot generates the same employee-facing totals even if salary records later change.
