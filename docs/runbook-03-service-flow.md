# billing-accounts-api-v6 — Service flow

## Processing sequence

1. Resolve the billing account and validate the typed external reference and amount. Lock operations reserve challenge funds within the available budget.
2. Consumption for a challenge replaces its matching lock. Engagement consumption can append a line item. Read back entries by reference before deciding whether to retry a timed-out write.

## Failure at the boundary

On a disputed balance, compare locks and consumed entries for the same reference and external type. Escalate a mismatch to the billing owner before posting a compensating entry.

Compare lock or consumption outcomes with project association and external-reference resolution. Keep line item amounts and member payment details out of general incident logs.

## References and evidence

- [src/billing-accounts/billing-accounts.service.ts](../src/billing-accounts/billing-accounts.service.ts) · [prisma/schema.prisma](../prisma/schema.prisma) · [src/salesforce-sync/salesforce-sync.service.ts](../src/salesforce-sync/salesforce-sync.service.ts)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
