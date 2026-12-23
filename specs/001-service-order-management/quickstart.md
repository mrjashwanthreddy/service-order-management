# Quickstart Validation: Initial Service Order Management

**Status**: Validation guide for the future implementation. No Compose file, application files,
database containers, identity provider, or wrapper have been created by this planning command.

## Prerequisites

1. Java 21 and Maven are installed. The implementation phase must add `pom.xml`, Maven Wrapper,
   and `compose.local.yaml` before the commands below can run.
2. The project owner reports Docker Desktop verified with Engine 29.10.2 and Compose 5.8.1.
   In this agent's current PowerShell session, `docker` is not on PATH. Open a terminal in which
   `docker version` and `docker compose version` work before using these instructions.
3. Create an untracked `.env.local` or supply equivalent environment values from a local secret
   source. The repository ignores root `.env.local` and `.env.*.local`. The Compose definition
   must fail on missing credentials. Never commit this file,
   tokens, private keys, or database passwords.
4. Before implementation, a human reviewer assesses the 40-item enterprise requirements-
   quality checklist. Its markers remain reviewer-owned. If items remain unchecked,
   `$speckit-implement` stops and requires explicit project-owner authorization to proceed.
   Specification and architecture/API approval do not mark checklist items complete.
5. The local developer supplies Keycloak bootstrap and synthetic-user secrets through an
   untracked environment source. The future realm import and idempotent local identity script
   set up and verify roles without storing credentials or tokens. The running application
   always validates JWTs; test-scoped JWT support may be used in API tests.

| Required local value | Use |
|---|---|
| `SOM_DB_NAME`, `SOM_DB_USER`, `SOM_DB_PASSWORD` | Application PostgreSQL database and host application connection. |
| `KC_DB_NAME`, `KC_DB_USER`, `KC_DB_PASSWORD` | Separate Keycloak PostgreSQL database. |
| `KC_BOOTSTRAP_ADMIN_USERNAME`, `KC_BOOTSTRAP_ADMIN_PASSWORD` | Initial local Keycloak administrator, supplied only at bootstrap. |
| `SOM_TEST_OPERATOR_PASSWORD`, `SOM_TEST_VIEWER_PASSWORD`, `SOM_TEST_DUAL_PASSWORD`, `SOM_TEST_NO_ROLE_PASSWORD` | Local synthetic identity provisioning; required only when running the setup script, never committed or printed. |
| `SOM_JWT_ISSUER_URI`, `SOM_JWT_AUDIENCE` | Host application JWT validation; local issuer is `http://localhost:8180/realms/som-local`, audience `som-api`. |

Compose uses `postgres:18.7-bookworm` twice and `quay.io/keycloak/keycloak:26.8.4`. It binds
only `127.0.0.1:5433` for application PostgreSQL and `127.0.0.1:8180` for Keycloak. Its private
Keycloak database and management port have no host binding. Named volumes preserve both
databases across a normal shutdown. PostgreSQL 18 volumes mount at `/var/lib/postgresql`.

## Start local infrastructure

After `compose.local.yaml` is added during implementation and `.env.local` is populated:

```powershell
docker version
docker compose version
docker compose --env-file .env.local -f compose.local.yaml config --quiet
docker compose --env-file .env.local -f compose.local.yaml up -d --wait
docker compose --env-file .env.local -f compose.local.yaml ps
```

The future Compose health checks must wait for both PostgreSQL instances via `pg_isready` and
for Keycloak's internal management `/health/ready` response. Keycloak's image lacks `curl`, so
the health check must use a supported Bash `/dev/tcp` probe or another tool present in the
pinned image. Do not publish port 9000. A non-healthy service blocks application startup.

## Configure the local identity provider

The future `config/keycloak/som-local-realm.json` imports realm `som-local`, roles
`ORDER_OPERATOR` and `ORDER_VIEWER`, audience `som-api`, an interactive PKCE client, and a
trusted `roles` claim mapper. The future idempotent
`scripts/local/setup-keycloak-identities.ps1` provisions four synthetic identities:
Operator-only, Viewer-only, dual-role, and no-role. It reads credentials from required untracked
environment values, does not echo or persist them, and verifies issuer, audience, and role
claims using only transient in-memory token material. Run it after Compose is healthy and before
API acceptance checks:

```powershell
.\scripts\local\setup-keycloak-identities.ps1
.\scripts\local\setup-keycloak-identities.ps1 -VerifyOnly
```

The local issuer must exactly match `http://localhost:8180/realms/som-local`. Check the issuer
reported by Keycloak discovery before starting the application:

```powershell
Invoke-RestMethod 'http://localhost:8180/realms/som-local/.well-known/openid-configuration' | Select-Object issuer, jwks_uri
```

Set the host application's database URL to `localhost:5433`, provide the database user/password
through its environment, and set `SOM_JWT_ISSUER_URI` and `SOM_JWT_AUDIENCE` to the values above.
The host process does not automatically import Compose's `.env.local`; pass the same required
values to the application through the local launch configuration or approved secret source.
Flyway must migrate the application database at startup and Hibernate must validate the schema.

## Build and test

From the repository root in PowerShell, after the implementation phase:

```powershell
.\mvnw.cmd --version
.\mvnw.cmd test
.\mvnw.cmd verify
```

`verify` must include PostgreSQL 18.7 Testcontainers integration, API contract, authorization,
architecture, and concurrent idempotency tests. The future `.github/workflows/ci.yml` must use
Java 21 and Maven Wrapper to run the same applicable suites; a missing Docker daemon or a
silently skipped required test fails CI. Testcontainers uses ephemeral databases and does not attach
the Compose volumes. A missing Docker connection must be reported as an infrastructure blocker,
not treated as a passing database test. The versioned OpenAPI artifact is
[contracts/service-orders.openapi.yaml](./contracts/service-orders.openapi.yaml); compare served
documentation with it during contract tests.

## Start the service

After Compose services are healthy and the trusted identity settings are configured:

```powershell
.\mvnw.cmd spring-boot:run
```

The service must apply the V1 Flyway migration, validate the schema, and expose only the
configured health/metrics endpoints. The local profile binds the application to
`127.0.0.1:8080`; Swagger UI and its OpenAPI document are loopback-only. API requests always
require JWTs. Local metrics require an Operator token; deployed documentation is disabled by
default.

## Shut down local infrastructure

Stop the host application first. Then run:

```powershell
docker compose --env-file .env.local -f compose.local.yaml down
```

Normal `down` preserves named PostgreSQL volumes and Keycloak realm/users. Removing volumes
would erase local orders and identity data, so any reset requires a separate explicit decision.

## Exercise the contract with synthetic data

Use a valid token issued for a synthetic `ORDER_OPERATOR` identity. The following request uses
only synthetic references; substitute a fresh idempotency reference for a new order:

```powershell
$headers = @{ Authorization = "Bearer $env:SOM_OPERATOR_TOKEN"; 'Idempotency-Key' = 'DEMO-REQ-001' }
$body = @{ customerReference = 'CUST-1001'; serviceType = 'BROADBAND'; orderType = 'ACTIVATION' } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri 'http://localhost:8080/api/v1/service-orders' -Headers $headers -ContentType 'application/json' -Body $body
```

Expected: **201**, one `SO-...` reference, `SUBMITTED`, and equal UTC `createdAt`/`updatedAt`.
Repeat the identical request, including from another authorized Operator: **200**, same order
reference and timestamps. Change `customerReference` while retaining the same key: **409** and
no new order. The problem body identifies the conflict without echoing order details or tokens.
Only surrounding ASCII spaces and horizontal tabs on a valid reference are trimmed before
validation and retry comparison; an invalid trimmed core or another control character is **400**.
For every application-visible reference in body, header, path, or query, 512 untrimmed
characters are permitted to reach canonical validation; 513 characters return **400** before
normalization. Test 512 characters consisting of surrounding spaces/tabs and a valid core,
513 raw characters, and 512 raw characters with an invalid core. Configure bounded server/proxy
message sizes separately, with enough headroom for every otherwise valid request; a transport
may reject oversized framing before application validation.
An unknown JSON property is **400** with a standard field
violation naming the property, and no order is created. Contract tests must cover these cases.
An injected three-attempt public-reference collision in an isolated test must produce **503**,
no persisted order or idempotency binding, and a successful later retry with the same key.
Verify each collision rolls back its own READ COMMITTED transaction before the next attempt,
and only SQLSTATE 23505 for `uq_service_orders_order_reference` triggers that retry. Other
constraint failures must not be mislabeled as public-reference collisions.

For a cancellation request, set `orderType` to `CANCELLATION` and include a synthetic
`serviceReference` such as `SERVICE-9001`. Expected: **201** and the reference appears in both
individual and list details. Omitting it is **400**. Supplying it on an activation is **400**.
An explicit JSON null `serviceReference` on activation is also **400**. This feature validates
the cancellation reference format, not whether the service exists.

Retrieve the created order by its public reference, then list and search using the contract's
`page`, `size`, `orderReference`, `customerReference`, `serviceType`, and `status` parameters.
Check exact AND filtering, newest-first order, total count, and stable adjacent pages when the
matching set is unchanged. New submissions between page requests may shift page boundaries.

## Security and outcome checks

- Viewer token: GET details/list succeeds; POST is **403**.
- Dual-role token: GET and POST succeed with Operator privileges.
- No-role token: all order operations are **403**.
- Missing/invalid token: all order operations are **401** with a Bearer challenge; safe
  standards-compliant parameters may be present, without tokens, credentials, customer data,
  or order details.
- Unknown but well-formed order reference: GET is **404**.
- Invalid reference or page size: **400** with field-specific validation detail.
- Problem responses include a correlation ID; logs use that ID and omit tokens, customer data,
  and idempotency references.
- Invalid or absent caller `X-Correlation-ID` is replaced with a safe 1–64-character effective
  ID in the response, never echoed or logged. The request contract accepts any header value
  that reaches the application; malformed HTTP header framing can be rejected by the transport.
- Check valid, invalid, and absent correlation IDs on both successful responses and 401/403
  errors generated in the Spring Security filter chain. The effective safe ID must match the
  response header and Problem body; the invalid raw value must not appear in either.
- Generated public `orderReference` values are one URL segment and exclude slash. External
  customer, service, and idempotency references may contain slash.

For SC-004, seed exactly 1,000 synthetic orders. After 50 warm-up requests per operation, issue
200 retrieval and 200 search requests across five simultaneous synthetic users. Use a search
mix of 50 exact order-reference, 50 exact customer-reference, 50 service-type/status, and 50
combined-filter requests, distributed across first and later pages. Measure
client-observed completion time from request send through complete response, calculate the
combined p95 and each operation's p95, and record hardware, image tags, dataset, request mix,
and counts. The approved target is at least 95% of retrieval/search requests within two seconds.
If Docker or the database is unavailable, report SC-004 as blocked, not passed.

For SC-002, run 100 reproducible synthetic trials: 20 same-operator identical retries,
20 different-payload conflicts, 20 cross-operator identical retries, 20 concurrent submissions
(10 identical and 10 conflicting), and 20 winner-rollback races. Record the random seed,
trial results, durable row count, and whether the original order/timestamps stayed unchanged.

| Success criterion | Requirement and validation evidence |
|---|---|
| SC-001 | FR-001–FR-004, FR-015; all four service/order combinations with synthetic references. |
| SC-002 | FR-006–FR-007; the 100-trial matrix above, including winner rollback. |
| SC-003 | FR-003, FR-015–FR-016, FR-018; missing, invalid, unknown, and wrong-order-type field matrix. |
| SC-004 | FR-008, FR-010–FR-012; 1,000-order/five-user response-time sample above. |
| SC-005 | FR-013–FR-014; 401/403 role matrix and safe error details. |
| SC-006 | FR-010–FR-012, FR-017; exact filters and adjacent pages for an unchanged set. |
