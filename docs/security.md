# Security · HR & Payroll Management

## Defensive design

- **Authentication:** Use a server-managed session or short-lived access token appropriate for the client and a revocable refresh mechanism.
- **Authorization:** Lock payroll input versions for approval and keep itemized computation with effective dates. Protect document downloads with authorization. Restrict salary exports and require approvals for correction runs.
- **Exposure:** Scope the API and screens to each role. Check this explicit denial scenario: Pay-rule change arrives after approval.
- **Sensitive data:** Limit payload fields and exports to operational need. Restrict backups, avoid raw payloads in logs and apply authorized retention.
- **Validation:** Validate input size, types, limits and enum values server-side. Use parameterized persistence and controlled rendering of rich text.
- **Transport and secrets:** Enforce HTTPS, use environment-managed secrets, restrict service identities, isolate the data tier and scope deployment access.
- **Audit:** Log business state transitions, changes to access policy and sensitive operations with a correlation ID and scoped actor reference.
- **Review reference:** [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) informs release acceptance. Domain-specific regulatory obligations require separate verification.
