# billing-accounts-api-v6 — Service overview

Maintains clients, billing accounts and budget reservations used by project and engagement workflows. Consumed entries and live locks contribute differently to the available balance.

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

Reviewed against [`develop@256d2bd4`](https://github.com/topcoder-platform/billing-accounts-api-v6/tree/256d2bd4ebffce1420413e2df7215d6e1b55e12a) and [`master@d7b97477`](https://github.com/topcoder-platform/billing-accounts-api-v6/tree/d7b974776436ecded45174ce5f59824fe4f10f54) on 10 December 2026. The release job identifies the artifact deployed for a particular run.

## Runbook

- [Architecture diagram](runbook-02-architecture.md)
- [Service flow](runbook-03-service-flow.md)
- [Data flow and classification](runbook-04-data-classification.md)
- [API and Swagger reference](runbook-05-api-reference.md)
- [Authentication and authorization](runbook-06-authentication-authorization.md)
- [Secrets and certificate management](runbook-07-secrets-certificates.md)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
- [Known risks and security exceptions](runbook-13-risks-exceptions.md)

## References and evidence

- [README.md](../README.md) · [.nvmrc](../.nvmrc)
- [Production workflow](https://github.com/topcoder-platform/billing-accounts-api-v6/blob/d7b974776436ecded45174ce5f59824fe4f10f54/.circleci/config.yml) · [Production target selection](https://github.com/topcoder-platform/billing-accounts-api-v6/blob/d7b974776436ecded45174ce5f59824fe4f10f54/deploy/prod.json) · [Production deployment job](https://app.circleci.com/workflow/b24f79aa-7697-4225-9ac3-f5fa697aabbe/job/e82982ae-4c77-4e69-8f5a-3766d876ee59) · [Merged production PR](https://github.com/topcoder-platform/billing-accounts-api-v6/pull/60)
