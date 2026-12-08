# HR & Payroll Management

**Concept / Architecture Study** · Shebayan technology

A salary or attendance correction can silently change a payroll run that employees already received. **Freeze an approved payroll snapshot.**

[Portfolio hub](https://github.com/ThisRobiul/shebayantechnology-software-portfolio)

![HR & Payroll Management cover showing payroll review and payslip detail.](assets/cover.png)

## Product and scope

For hr coordinators, payroll accountants and reviewers. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.

বেতন হিসাব, অনুমোদিত পে-রান ও কর্মীর নিজের পে-স্লিপে নিরাপদ প্রবেশের নকশা।



## Engineering decisions

- **Architecture:** HR workspace → Payroll calculation service → Private payroll store. PostgreSQL snapshots, deterministic computation, restricted document storage.
- **Consistency:** Lock payroll input versions for approval and keep itemized computation with effective dates. Protect document downloads with authorization. Restrict salary exports and require approvals for correction runs.
- **Trade-off:** A deterministic calculation model supports recomputation for audit, but approval freezes the employee-facing value. Jurisdiction-specific statutory rules require confirmation.

![Reference architecture for HR & Payroll Management](assets/diagrams/architecture.png)

## Follow the workflow

1. Freeze effective inputs.
2. Calculate gross, adjustments and net.
3. Review and approve.
4. Issue payslips and record later corrections separately.

Intended outcome: An approved payroll snapshot generates the same employee-facing totals even if salary records later change.

## Features and operating roles

- Employee records
- Attendance and leave
- Salary and deductions
- Approval and payslips
- Adjustments and reports

HR maintains employee records. Payroll preparer builds runs. Approver authorizes release. Employee reads their own payslip.

## Data, API and security

The core model covers `payroll_run` and related records. The reference write route is `POST /v1/payroll-runs` with a scoped payroll approver. Bind each payroll run to approved rule versions and effective-dated salary and attendance inputs. Store immutable computation details. Pay corrections in an adjustment run. Protect payslips with employee ownership and keep salary values out of routine logs.

## UI, test strategy and deployment

[Workflow preview](docs/ui-ux-design.md) · [Proposed acceptance matrix](docs/testing.md) · [Deployment boundary](docs/deployment.md)

## Roadmap and limitations

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. Review prerequisites and next scope in the [roadmap](docs/roadmap.md).

## Technical documentation

[Overview](docs/overview.md) · [Problem Statement](docs/problem-statement.md) · [Requirements](docs/requirements.md) · [System Architecture](docs/system-architecture.md) · [Database Design](docs/database-design.md) · [Api Design](docs/api-design.md) · [Ui Ux Design](docs/ui-ux-design.md) · [User Roles](docs/user-roles.md) · [Workflows](docs/workflows.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Deployment](docs/deployment.md) · [Technical Decisions](docs/technical-decisions.md) · [Roadmap](docs/roadmap.md) · [Limitations](docs/limitations.md)

## Portfolio and examples

[Examples](examples/sample-workflow.md) · [Reference OpenAPI](examples/openapi.json) · [Interview walkthrough](portfolio/interview-explanation.md) · [Architecture presentation](portfolio/project-presentation.md) · [LinkedIn post](portfolio/linkedin-post.md)

[Shebayan technology](https://shebayantechnology.com/) · [Robiul Islam](https://github.com/ThisRobiul)
