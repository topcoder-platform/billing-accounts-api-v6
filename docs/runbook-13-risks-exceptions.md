# billing-accounts-api-v6 — Known risks and security exceptions

## Operational risk

On a disputed balance, compare locks and consumed entries for the same reference and external type. Escalate a mismatch to the billing owner before posting a compensating entry.

## Exception status

Formal acceptance requires the restricted Security exception register. No approval identifier, expiry or residual-risk sign-off for this scenario was established by this source review.

## Accountability

The service owner tracks mitigation and closure evidence. Security maintains any formal acceptance, affected environment and artifact, compensating control, review date and expiry. Confirm current status in that register for the audit period.

## References and evidence

- [src/billing-accounts/billing-accounts.service.ts](../src/billing-accounts/billing-accounts.service.ts) · [prisma/schema.prisma](../prisma/schema.prisma)
- [README.md](../README.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
