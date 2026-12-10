# billing-accounts-api-v6 — Authentication and authorization

## Trust decision

Controller roles apply to human callers and operation scopes to machines. Detail reads also use project relationships to determine which line items and markup information the caller can see.

## Verification

For an authorized test identity, compare the requested operation, caller class and target resource with the policy in the linked implementation. Verify an allowed case and the corresponding denial in a controlled environment. Retain the policy revision and outcome. Omit credentials, raw claims and personal identifiers from audit evidence.

## References and evidence

- [src/billing-accounts/billing-accounts.controller.ts](../src/billing-accounts/billing-accounts.controller.ts) · [src/auth/guards/roles.guard.ts](../src/auth/guards/roles.guard.ts) · [src/auth/guards/scopes.guard.ts](../src/auth/guards/scopes.guard.ts)
- [Data flow and classification](runbook-04-data-classification.md)
