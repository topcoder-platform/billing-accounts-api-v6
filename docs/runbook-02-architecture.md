# billing-accounts-api-v6 — Architecture diagram

Maintains clients, billing accounts and budget reservations used by project and engagement workflows. Consumed entries and live locks contribute differently to the available balance.

```mermaid
flowchart LR
    inputNode["Project and finance clients"] -->|"HTTPS"| serviceNode["billing-accounts-api-v6 on ECS"]
    serviceNode -->|"read and write billing ledger"| dep0["PostgreSQL"]
    serviceNode -->|"resolve or synchronize account relationships"| dep1["Salesforce"]
```

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

## References and evidence

- [src/billing-accounts/billing-accounts.service.ts](../src/billing-accounts/billing-accounts.service.ts) · [prisma/schema.prisma](../prisma/schema.prisma) · [src/salesforce-sync/salesforce-sync.service.ts](../src/salesforce-sync/salesforce-sync.service.ts)
- [Production target selection](https://github.com/topcoder-platform/billing-accounts-api-v6/blob/d7b974776436ecded45174ce5f59824fe4f10f54/deploy/prod.json)
- [Restricted infrastructure evidence](https://github.com/topcoder-platform/v6-services-iac/blob/dee28e8a34b08f5c049c863f49560f96f01b7ae7/services/billing-accounts-api-v6/deploy/prod-baseline.json)
