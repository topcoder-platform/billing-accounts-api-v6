# billing-accounts-api-v6 — Data flow and classification

## Personally identifiable information (PII)

**Contact details.** Salesforce account metadata in the Client table includes billing street, city, state, postal code, country and phone. Treat these as PII when they identify a named contact or a sole proprietor. [schema.prisma](../prisma/schema.prisma)

**Member-linked records.** Billing-account access rows contain user IDs. The member lookup can resolve them to handles for display. Restrict grants and any financial extract that links an identifiable member to an account or payment. [members-lookup.service.ts](../src/common/members-lookup.service.ts)

## Data in motion

Resolve the billing account and validate the typed external reference and amount. Lock operations reserve challenge funds within the available budget. Consumption for a challenge replaces its matching lock. Engagement consumption can append a line item. Read back entries by reference before deciding whether to retry a timed-out write.

| Boundary | Data or operation | Handling |
| --- | --- | --- |
| Business data | Client accounts, budget, markup, member payment amounts and access grants | Confidential commercial and financial data. |
| PostgreSQL billing ledger | Account, lock, consumption and access rows | Treat ledger exports as confidential. Preserve typed external references for reconciliation. |
| Authorized account reader | Projected budget totals and eligible line items | Apply project membership and role-dependent field visibility before export. |
| Diagnostic record | Time, operation, status and redacted correlation reference | Internal operational data. Restrict access to any identifier that can be joined back to a person. |
| Authentication boundary | Credentials, tokens and signed capabilities used by this workload | Restricted. Keep values out of URLs shared for support, exports and scan evidence. |

## Persistence and disclosure

Controller roles apply to human callers and operation scopes to machines. Detail reads also use project relationships to determine which line items and markup information the caller can see.

Use the classifications above as engineering handling guidance. The data owner supplies the applicable retention period and deletion schedule for each production store and export.

## References and evidence

- [prisma/schema.prisma](../prisma/schema.prisma) · [src/billing-accounts/billing-accounts.service.ts](../src/billing-accounts/billing-accounts.service.ts) · [src/salesforce-sync/salesforce-sync.service.ts](../src/salesforce-sync/salesforce-sync.service.ts)
- [Architecture diagram](runbook-02-architecture.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
