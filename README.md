# Topcoder Billing Accounts & Clients API (NestJS + Prisma)

**Project structure:**
- NestJS project
- Prisma schema for Clients, Billing Accounts, Locked & Consumed amounts
  - BillingAccount `id` is a Postgres `INT` auto-increment sequence (numeric, increasing)
- Endpoints:
  - `GET /billing-accounts` 
  - `POST /billing-accounts` 
  - `GET /billing-accounts/:billingAccountId` (includes locked/consumed arrays + budget totals; line items expose `amount`, `memberPaymentAmount`, `date`, `externalId`, `externalType`, `externalName`, and `challengeId` only for challenge compatibility; copilot, project-scoped, and Talent Manager callers only receive line items for projects they belong to; copilot-only callers receive `memberPaymentsRemaining` instead of raw `markup`)
  - `GET /billing-accounts/users/:userId` (list billing accounts accessible by the given Topcoder user ID — resolved via Salesforce resource object)
  - `PATCH /billing-accounts/:billingAccountId`
  - `PATCH /billing-accounts/:billingAccountId/lock-amount` (challenge-only typed reference; non-negative amount; 0 amount = unlock; rejects insufficient remaining funds)
  - `PATCH /billing-accounts/:billingAccountId/consume-amount` (positive amount; challenge typed references delete the matching lock and overwrite consumed; engagement typed references append a consumed row; rejects insufficient remaining funds)
  - `GET /billing-accounts/:billingAccountId/users` (list users with access)
  - `POST /billing-accounts/:billingAccountId/users` (grant access; accepts `{ param: { userId } }` or `{ userId }`)
  - `DELETE /billing-accounts/:billingAccountId/users/:userId` (revoke access)
  - `GET /billing-accounts/:billingAccountId/users/:userId/access` (boolean access check)
  - `GET /clients` (search by name/codeName/status/date range; sort & pagination)
  - `GET /clients/:clientId`
  - `PATCH /clients/:clientId`
  - `POST /clients`

**Authorization**
- JWT middleware via `tc-core-library-js` attaches `req.authUser`
- Guards for Roles (e.g., `Administrator`) and M2M Scopes are provided.
- Billing-account management endpoints accept `administrator`, `Talent Manager`,
  and `Topcoder Talent Manager` JWT roles; read-only billing-account lookups
  also continue to allow `copilot`, `Project Manager`, and `Topcoder Project Manager`.
  The detail endpoint additionally accepts `Topcoder User` so project-member
  callers from Work can be authorized by project membership.
  Project-scoped billing-account readers are restricted to billing accounts
  granted to their own user id on `GET /billing-accounts`. On
  `GET /billing-accounts/:billingAccountId`, Project Manager callers can read
  billing accounts granted to their own user id or assigned to non-deleted
  projects. Plain `Topcoder User` project-member callers need a
  management or copilot project role for the project fallback.
  Copilot-only callers receive billing-account responses with `markup` omitted
  and `memberPaymentsRemaining` derived server-side as total remaining minus
  the total remaining markup amount. Billing-account detail responses include
  per-line-item `memberPaymentAmount` values that separate member-payment
  subtotals from ledger amounts that include markup. On detail responses,
  copilot, project-scoped, and Talent
  Manager callers only receive locked/consumed line items whose challenge or
  engagement project maps to an active `project_members` row for their user id.
  Line items with unresolved project access are omitted for those callers.
  Projects DB access checks try both the configured connection search path and
  the explicit `projects` schema so deployments do not need to rely on a
  schema-qualified `PROJECTS_DB_URL`. Those checks compare ids as normalized
  text so legacy varchar project columns and newer numeric project columns both
  work.
  Role checks are case-insensitive so mixed token casing does not block access.
- Configure env: `AUTH_SECRET` or `AUTH0_URL/AUDIENCE/ISSUER` as needed.

## Quickstart

Requires Node.js 26.13.1, matching `.nvmrc` and the production container.
The production container runs as the unprivileged `app` user with UID and GID
`10001`; database migrations and the API process use that identity.

```bash
cp .env.example .env
# edit .env and set DATABASE_URL, auth vars, etc.

pnpm i
pnpm run prisma:generate
pnpm run prisma:migrate

pnpm run dev
# or
pnpm run build && pnpm start
```

## Client and billing-account metadata

The Prisma schema matches the nullable Salesforce metadata columns verified in
production on 2026-10-06. Migration `20260928000000_add_salesforce_metadata` is
already recorded in production; the restored migration file has the same checksum.
Use the normal migration deployment on environments that have not applied it.

| Model | Additional fields |
| --- | --- |
| Client | `salesforceAccountId`, `accountStatus`, `billingStreet`, `billingCity`, `billingState`, `billingPostalCode`, `billingCountry`, `phone`, `website`, `industry`, `parentId`, `paymentTerms` |
| BillingAccount | `salesforceBillingAccountId`, `billingAccountType`, `billingNotes`, `billingFrequency`, `opportunity`, `subscription`, `spoc`, `secondarySpoc`, `costCenter`, `workdayContractNumber` |

All fields are optional strings. POST and PATCH accept them; PATCH preserves
omitted fields and clears fields explicitly set to `null`. Salesforce reference
IDs must be 18 alphanumeric characters. DTO length limits match the database's
VARCHAR limits; billing notes allow up to 32,768 characters. Salesforce account
and billing-account IDs are unique when populated; conflicts return HTTP 409.

Client POST keeps its `{ "param": { ... } }` wrapper; client PATCH and both
billing-account writes use a flat body. For example:

```json
{
  "param": {
    "name": "Example client",
    "salesforceAccountId": "001000000000001AAA",
    "billingCity": "Hobart",
    "paymentTerms": "Net 30"
  }
}
```

Client and billing-account list, detail, create, and update responses include the
stored metadata. Billing-account list/detail also include it in their nested
client. `GET /billing-accounts/users/:userId` retains Salesforce membership and
summary values, adding stored billing metadata and the client for matching local
accounts. Unmatched Salesforce summaries remain unchanged. This enrichment does
not expose raw markup. Access-grant and budget-ledger endpoints retain their
existing specialized response shapes.

`GET /v6/billing-accounts?opportunity={salesforceOpportunityId}` filters the
`BillingAccount.opportunity` column. It accepts a 15- or 18-character Salesforce
opportunity ID (the `006` prefix) and matches the case-sensitive first 15
characters so legacy and full IDs resolve the same accounts. It composes with
existing access restrictions, filters, sorting, and pagination. Inactive
accounts are included unless `status` is specified. Projects API uses this
filter to resolve the current account and project for the Sales opportunity
popup. Deploy this filter before the Projects API opportunity enrichment.

`accountStatus` is CRM metadata, separate from `status` (`ACTIVE`/`INACTIVE`).
Client `paymentTerms` is separate from billing-account `paymentTerms`.
`subscription` is a Salesforce reference, separate from `subscriptionNumber`;
`billingNotes` is separate from `description`. These references, including
`parentId`, are Salesforce IDs, not local foreign keys.

For regression checks, run `pnpm build && pnpm test:metadata`. Database/API tests
require `TEST_DATABASE_URL` pointing to a disposable local PostgreSQL database
whose name ends in `_test`, with all migrations applied. They use a temporary
HTTP server with test authentication and a stubbed Salesforce lookup; no
production or Salesforce writes are made. For example, after configuring a local
PostgreSQL instance:

```bash
export TEST_DATABASE_URL='postgresql://postgres:postgres@127.0.0.1:5432/billing_metadata_test?schema=billing-accounts'
DATABASE_URL="$TEST_DATABASE_URL" pnpm exec prisma migrate deploy
pnpm test:metadata
```

## Salesforce integration

### Administrator metadata sync

`POST /v6/billing-accounts/salesforce-sync` (no body) copies every extra metadata
field listed above from Salesforce into existing clients and billing accounts,
including `Opportunity__c` → `BillingAccount.opportunity`. It requires a valid
user JWT with the `administrator` role (case-insensitive). Talent Managers,
anonymous callers and M2M tokens with billing/client scopes alone are rejected.

Configure `SALESFORCE_API_CONSUMER_KEY`, `SALESFORCE_API_CONSUMER_SECRET`,
`SALESFORCE_LOGIN_URL` (default `https://topcoder.my.salesforce.com`) and optionally
`SALESFORCE_API_VERSION` (default `v65.0`). This is the same client-credentials
Connected App flow used by the Sales report in reports-api-v6; grant the integration
user read access to Account and Topcoder_Billing_Account__c and all mapped fields.
Keep credentials in server environment configuration. The existing JWT-bearer
membership lookup below retains its separate configuration.

Matching uses `Account.Topcoder_Client_id__c` → `Client.id` and
`Topcoder_Billing_Account__c.TopCoder_Billing_Account_Id__c` → `BillingAccount.id`,
or an already-stored Salesforce record ID (15/18-character forms are equivalent).
Names are never used. Duplicate platform IDs, conflicting stored identities and
Salesforce records owned by another local row are skipped and counted. Missing
matches leave local rows unchanged. Both Salesforce queries follow every page;
all local records, including inactive ones, are scanned in batches of 500.

Salesforce nulls clear mirrored metadata. Names, operational status, dates,
financial fields, local foreign keys, ledger entries and access grants remain
unchanged. The endpoint creates/deletes no local rows and never writes Salesforce.
All updates commit in one transaction; upstream, database or timeout failures roll
back the run. Repeating a completed sync does not rewrite unchanged rows. A
PostgreSQL advisory transaction lock prevents simultaneous syncs across replicas
(HTTP 409). The transaction timeout is five minutes; configure gateway/proxy
timeouts to allow the UI's six-minute request window.

HTTP 200 is returned after commit with counts for each model:

```json
{
  "clients": { "scanned": 4, "updated": 1, "unchanged": 1, "unmatched": 1, "conflicted": 1 },
  "billingAccounts": { "scanned": 2, "updated": 2, "unchanged": 0, "unmatched": 0, "conflicted": 0 }
}
```

Missing configuration returns 503; Salesforce authentication/query failures return
sanitized 502 errors. A failed or disconnected HTTP request can have an uncertain
outcome; refresh and retry after any active run finishes. The sync is idempotent.

Run `pnpm build && pnpm test:sf-sync`. To also exercise real JWT authorization,
PostgreSQL writes, rollback and concurrent-run locking, set `TEST_DATABASE_URL`
to a disposable local database ending in `_test` and deploy migrations first as
shown in the metadata testing section. Salesforce responses are synthetic in tests;
no production data or credentials are required.

- This service can resolve billing accounts a user has access to via Salesforce. To enable Salesforce calls, configure the following environment variables in `.env` (see `.env.example`):
  - `SALESFORCE_CLIENT_ID` — Connected App client ID
  - `SALESFORCE_SUBJECT` — integration user username (subject for JWT)
  - `SALESFORCE_CLIENT_KEY` — PEM private key for the connected app (escape newlines as `\\n` in single-line `.env` files)
  - `SALESFORCE_AUDIENCE` — login URL (default `https://login.salesforce.com`, use `https://test.salesforce.com` for sandbox)

- Optional overrides for field names returned by your Salesforce org are available via `SFDC_BILLING_ACCOUNT_NAME_FIELD`, `SFDC_BILLING_ACCOUNT_MARKUP_FIELD`, and `SFDC_BILLING_ACCOUNT_ACTIVE_FIELD`.

- Once configured, you can call `GET /v6/billing-accounts/users/:userId` to obtain billing accounts the specified user has access to (the service authenticates to Salesforce using JWT Bearer flow and queries resource objects).

## Import scripts

- Legacy import (clients, billing accounts, challenge budgets):
  - `pnpm run import:legacy -- <file1.json> [file2.json ...] [--defaultClientId=<id>]`

- BillingAccountAccess import (from time_oltp exports):
  - Requires `MEMBER_DB_URL` in `.env` pointing to the Members DB.
  - Usage:
    - `pnpm run import:access -- /mnt/export/billing_accounts/time_oltp:project_manager_1.json /mnt/export/billing_accounts/time_oltp:user_account_1.json`
  - The script will:
    - Read `time_oltp:project_manager` and `time_oltp:user_account` records
    - For each project manager row, map `project_id` to `BillingAccountAccess.billingAccountId`
    - Lookup the matching `user_account` by `user_account_id`, then query the Members DB by `user_name` (handle)
    - Upsert `BillingAccountAccess` for the resolved `userId`

- Engagement payment consumed backfill:
  - Required env:
    - `DATABASE_URL` for billing-accounts-api-v6.
    - `FINANCE_DB_URL` for tc-finance-api (`winnings` and `payment`).
    - `ENGAGEMENTS_DB_URL` for engagements-api-v6 (`EngagementAssignment` and `Engagement`).
    - `PROJECTS_DB_URL` for projects-api-v6 (`projects.billingAccountId`, matching the trusted project lookup used by engagements-api-v6).
    - Optional `TGBillingAccounts` for finance-compatible TopGear exemptions. If unset, the script uses finance's default exempt accounts `80000062,80002800`.
  - Dry run:
    - `pnpm run backfill:engagementPayments -- --dry-run`
    - Dry run is the default. It reads finance engagement payments, resolves assignment/project/billing account context, plans inserts/updates, and writes a JSON audit report under `scripts/output/`.
  - Apply:
    - `pnpm run backfill:engagementPayments -- --apply`
    - Optional filters: `--assignmentId=<id>[,<id>]`, `--winningId=<id>[,<id>]`, `--since=<iso-date>`, `--until=<iso-date>`, `--limit=<n>`, `--report=<path>`.
  - Behavior:
    - Uses `payment.challenge_markup` first as a markup rate and computes `total_amount + (total_amount * challenge_markup)`.
    - If `payment.challenge_markup` is absent and `payment.challenge_fee` is present, treats `challenge_fee` as an absolute fee amount, computes `total_amount + challenge_fee`, and records the row in the `absoluteFee` audit bucket.
    - If neither finance value is present, falls back to the current `BillingAccount.markup` and records that fallback in the audit report.
    - Skips automated consumed-row planning for TopGear-exempt billing accounts and records those payments in the `exemptBillingAccounts` audit bucket.
    - Apply mode runs billing mutations, post-apply total calculation, and report writing inside one billing database transaction. If a write, verification read, or report write fails before commit, the billing mutations are rolled back.
    - Reconciles one assignment-level aggregate row for historical idempotency. Existing correct rows are left alone; a single incorrect row is updated; multiple existing rows are only moved when their total already matches the legacy expected amount.
    - Exceptions such as missing assignments, missing project billing accounts, missing billing accounts, and ambiguous consumed duplicates are reported without blocking resolvable assignments.
  - Validation:
    - The dry-run/apply report includes expected legacy totals and current/projected billing totals.
    - `verify:engagementPayments` invokes `psql` directly, so export `DATABASE_URL` in the shell before running it.
    - If the source schemas are visible in one Postgres session, run:
      - `pnpm run verify:engagementPayments -- -v finance_schema=finance -v engagements_schema=public -v projects_schema=projects -v billing_schema=billing-accounts -v exempt_billing_account_ids=80000062,80002800`
    - The verification SQL lists mismatches between expected legacy engagement-payment consumes and `ConsumedAmount` rows with `externalType = ENGAGEMENT`. TopGear-exempt accounts are reported separately as `topgear_exempt_*` statuses.
  - Rollback:
    - Use the JSON report from the apply run. A successful apply only commits after that report is written. Delete rows listed with `action: "insert"` and `createdId`; restore rows listed with `action: "update_single"` from `previous`; restore rows listed with `action: "move_existing_rows"` from their `existingRows` billing account ids.
    - If apply mode exits with an error before writing the report, the transaction rolled back and there should be no partial billing-ledger changes from that run.
    - If apply mode exits with an error after a report file exists, run the verifier or a dry run before rollback; the billing transaction should have committed all planned actions or none.

## Downstream Usage

- This service is consumed (directly or indirectly) by multiple Topcoder apps. The pointers below help with debugging.

**platform-ui**

- Admin pages use v6 endpoints to manage Clients, Billing Accounts, and Billing Account resources (users):
  - Search billing accounts: `GET /v6/billing-accounts?{filters}&page&perPage&sortBy&sortOrder`.
  - Get billing account detail: `GET /v6/billing-accounts/{id}`.
  - Create billing account: `POST /v6/billing-accounts`.
  - Update billing account: `PATCH /v6/billing-accounts/{id}`.
  - List billing account users: `GET /v6/billing-accounts/{id}/users`.
  - Add billing account user: `POST /v6/billing-accounts/{id}/users` with `{ param: { userId } }`.
  - Remove billing account user: `DELETE /v6/billing-accounts/{id}/users/{userId}`.
  - Search clients: `GET /v6/clients?{filters}&page&perPage&sortBy&sortOrder`.
  - Get client detail: `GET /v6/clients/{id}`.
  - Create client: `POST /v6/clients`.
  - Update client: `PATCH /v6/clients/{id}`.
- Key references in the UI codebase:
  - `platform-ui/src/apps/admin/src/lib/services/billing-accounts.service.ts`
  - `platform-ui/src/apps/admin/src/lib/services/client.service.ts`
  - `platform-ui/src/apps/admin/src/lib/hooks/useManageBillingAccounts.ts`
  - `platform-ui/src/apps/admin/src/lib/hooks/useManageBillingAccountDetail.ts`
  - `platform-ui/src/apps/admin/src/lib/hooks/useManageBillingAccountResources.ts`
  - `platform-ui/src/apps/admin/src/lib/hooks/useManageAddBillingAccount.ts`
  - `platform-ui/src/apps/admin/src/lib/hooks/useManageAddBillingAccountResource.ts`
- Local dev proxy maps the Billing Accounts & Clients routes to this service:
  - See `platform-ui/src/config/environments/local.env.ts` for entries routing `/v6/billing-accounts` and `/v6/clients` (and `/v5/billing-accounts`) to `http://localhost:3010`.
  - Swagger is available at `http://localhost:<PORT>/v6/billing-accounts/api-docs` (default `<PORT>` is `3000` per `.env.example`). Adjust the proxy or service port as needed.

**community-app**

- Doesn't use

**work-manager**

- Work Manager does not call this API directly. It loads billing account options and selections through the Projects API, e.g.:
  - `GET {PROJECTS_API_URL}/{projectId}/billingAccounts`
  - `GET {PROJECTS_API_URL}/{projectId}/billingAccount`
- Key references in the Work Manager codebase:
  - `work-manager/src/services/projects.js`
  - UI wiring in containers/components under `work-manager/src/containers/Challenges` and `work-manager/src/components/`
- If/when Work Manager migrates to call this service directly, equivalent v6 endpoints include:
  - Search/list: `GET /v6/billing-accounts?{filters}` (supports `userId`, `clientId`, `status`, and date range filters)
  - Detail: `GET /v6/billing-accounts/{id}`
  - Access check: `GET /v6/billing-accounts/{id}/users/{userId}/access`

## Shared authentication and bus client (v6 refresh)

This branch uses `tc-core-library-js` **4.0.0-rc.1**. Use its named
`createJwtVerifier` / `createJwtAuthenticator`, `createM2MClient`, and
`createBusApiClient` exports for shared authentication and bus API publishing.
Service-specific roles, scopes, sessions and ownership checks remain in this service.
The former bus wrapper dependency and local JWT cryptography must not be reintroduced.

RSA verification requires an exact configured issuer and audience (`JWT_AUDIENCE`
for client tokens, `AUTH0_AUDIENCE` for machine/API tokens, or this service's explicit
issuer-policy settings). HMAC secrets must be at least 32 bytes; no default secret
is supplied. Expiry is enforced. Machine identity comes from the shared verifier,
not the presence of scopes. Supply real development credentials through the service's
existing environment configuration before deployment.

Bus publishers use `createBusApiClient(config).postEvent(event)` with the existing
event envelope and optional key. Configure `BUSAPI_URL` for v6 and the existing
OAuth credentials/token provider. The client uses bounded HTTPS requests and does
not retry POSTs automatically. Application retry/outbox behavior remains local.

See the [core migration guide](https://github.com/topcoder-platform/tc-core-library-js/blob/v4.0.0-rc.1/MIGRATION.md)
for the API mapping, compatibility requirements, and rollout scope.

## Alpine Node runtime packages

Container stages that install Node through APK constrain `nodejs-current` to the
major version in `NODE_VERSION`, rather than an exact Alpine package revision.
Alpine replaces older patch packages in its repositories; the compatible pin
allows current security patches while a build-time check rejects a different
Node major. The runtime keeps Alpine's dynamically linked Node and system
libraries. Existing non-root users and application entrypoints are preserved.
Build stages using a versioned official Node image retain their configured
version, and pnpm build arguments are explicitly declared in the consuming stage.

## Dependency security validation

The November 2026 refresh pins `tc-core-library-js` to a reviewed immutable
revision and upgrades vulnerable transitive dependencies. Legacy glob consumers
use the tested minimatch adapter in `tools/minimatch-compat`. Run
`pnpm test:dependency-compat` after changing matcher overrides. Run PostgreSQL
suites together with `node --test --test-concurrency=1 tests/*.test.cjs` against
a fresh local `*_test` database, because the Salesforce sync suite asserts
whole-database scan counts. JWT fixtures use a secret of at least 32 bytes and
distinguish authentication failures (401) from authorization failures (403).

## Production technical and security runbook

[Service overview and runbook contents](docs/runbook-01-service-overview.md)
