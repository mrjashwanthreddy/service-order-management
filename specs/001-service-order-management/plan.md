# Implementation Plan: Initial Service Order Management

**Branch**: `feature-001` (existing branch; no branch hook ran) | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Status**: Specification, architecture, API design, and analysis remediations C1/S1–S4/G1/
C2/T1–T2/D1–D3 approved by the project owner on 2026-12-23 and recorded in
[spec.md](./spec.md). The reviewer-owned checklist remains unchecked; its human requirements-
quality gate precedes implementation. Implementation and release verification remain open.
Constitution version: **1.0.0**.

## Summary

Build a single deployable service order module that lets authenticated operations users submit,
retrieve, list, and search activation and cancellation orders. The module uses a cleanly bounded
Spring Boot application, PostgreSQL/Flyway persistence, an OpenAPI-first `/api/v1` REST contract,
JWT role authorization, and an atomic database-enforced idempotency path. Service provisioning,
external CRM/billing, frontend, and later order transitions remain out of scope.

The design inputs are [research](./research.md), [data model](./data-model.md),
[OpenAPI contract](./contracts/service-orders.openapi.yaml), and [validation guide](./quickstart.md).
Local development infrastructure is planned as Docker Compose with PostgreSQL and Keycloak;
this refinement does not create a Compose file or start containers.

## Technical Context

**Language/Version**: Java 21 LTS; Spring Boot 4.2.0 (stable as of 2026-12-23).  
**Primary Dependencies**: Boot 4 `spring-boot-starter-webmvc`,
`spring-boot-starter-security-oauth2-resource-server`, `spring-boot-starter-data-jpa` with
Hibernate, `spring-boot-starter-validation`, `spring-boot-starter-flyway`,
`flyway-database-postgresql`, PostgreSQL driver, `spring-boot-starter-actuator`, and
`springdoc-openapi-starter-webmvc-ui` 3.2.1. Maven 3.9.8 and Maven Wrapper.  
**Storage**: PostgreSQL 18.7; one `service_orders` aggregate table, versioned Flyway migrations,
unique public order and module-wide idempotency references. Separate local PostgreSQL 18.7
instance/database for Keycloak identity state.  
**Testing**: JUnit, Mockito, Spring MVC/security tests, OpenAPI contract checks, PostgreSQL
Testcontainers, concurrent submission integration tests, and SC-004 performance validation.  
**Target Platform**: JVM service on Windows for local development with Docker Compose 5.8.1 and
Docker Engine 29.10.2 reported by the project owner; container-capable CI/server environment.
No production host is specified.  
**Project Type**: Single Maven service, modular monolith, REST API.  
**Performance Goals**: With 1,000 synthetic orders and five concurrent users, at least 95% of
retrieval/search requests complete within two seconds (SC-004).  
**Constraints**: URL-safe public references; application-visible untrimmed reference maximum
512 before canonical validation; 1-based pages, default size 20, maximum 100;
current-set pagination without cross-request snapshots; UTC timestamps; JWT validation in every
runtime profile; no embedded credentials or sensitive fixtures.  
**Scale/Scope**: One service order module and four service/order combinations. Only SUBMITTED
status is created; no provisioning, external CRM/billing, frontend, reporting, or status changes.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Before research | After design / evidence |
|---|---|---|
| I. Java Platform and Build | Pass: Java 21, Boot, Maven required | Pass: pinned 4.2.0 baseline and Wrapper planned; dependency resolution pending build creation. |
| II. Modular Monolith and Clean Architecture | Pass: one deployable, explicit layers | Pass: domain/application/infrastructure/api boundaries and architecture test defined. |
| III. Persistence and Schema Evolution | Pass: JPA, PostgreSQL, Flyway required | Pass: model, unique constraints, indexes, V1 migration, Hibernate validate, persistent local volume and migration recovery defined. |
| IV. API Contracts First | Pass: contract required before code | Pass: OpenAPI artifact created with DTOs, errors, security, and versioned paths; architecture/API contract approved with final refinements. |
| V. Security and Validation | Pass: role matrix and input rules known | Pass: Keycloak local issuer, JWT validation, 401/403 behavior, field constraints and safe errors defined. |
| VI. Layered Verification | Pass: all test layers required | Pass: unit, isolated PostgreSQL Testcontainers integration, API contract, security, concurrency, performance coverage and a mandatory Java 21 Maven CI workflow planned; required tests cannot silently skip. |
| VII. Transactions and Idempotency | Pass: module-wide retry semantics approved | Pass: atomic unique-index insert, transaction boundary, conflict read, race tests defined. |
| VIII. Operational Observability | Pass: logs/IDs/metrics required | Pass: JSON logs, correlation ID, outcome/latency metrics and health signals defined. |
| IX. Spec-Driven Delivery and Approval | Pass: approved spec recorded | Pass: specification, architecture/API and remediation approval recorded; human requirements-quality checklist gate precedes implementation, and release approval remains open. |
| X. Secret and Test Data Hygiene | Pass: synthetic-only and no secrets | Pass: required environment credentials, ignored local file, synthetic identities, masked logs/metrics defined. |

There are no constitutional exceptions or blocking design decisions for task generation. The
plan must be rechecked against the constitution during implementation and before release.

## Project Structure

### Documentation (this feature)

```text
specs/001-service-order-management/
  spec.md
  plan.md
  research.md
  data-model.md
  contracts/service-orders.openapi.yaml
  quickstart.md
  checklists/requirements.md
  tasks.md                         # created only by $speckit-tasks
```

### Source Code (repository root)

Planned structure for the implementation phase; none of these application files is created by
this planning command:

```text
pom.xml
mvnw, mvnw.cmd, .mvn/wrapper/
compose.local.yaml                  # future local infrastructure definition
.env.local                         # developer-created and ignored, never committed
src/main/java/com/telecom/som/
  ServiceOrderManagementApplication.java
  serviceorder/
    domain/                       # value objects, rules, aggregate; no framework imports
    application/                  # use cases and ports
    infrastructure/persistence/   # JPA model, repository, atomic insert adapter
    infrastructure/security/      # JWT role mapping and policy wiring
    api/                          # controllers, DTOs, validation, errors
  shared/                         # correlation and observability concerns only
src/main/resources/
  application.yml
  db/migration/V1__create_service_orders.sql
src/test/java/com/telecom/som/
  serviceorder/domain/             # rule unit tests
  serviceorder/application/        # use case unit tests
  serviceorder/infrastructure/     # PostgreSQL and concurrent integration tests
  serviceorder/api/                # REST, auth, and contract tests
  architecture/                   # dependency boundary tests
```

**Structure Decision**: A single Maven artifact avoids premature deployable services. The
`serviceorder` package owns its domain and adapters; shared code is restricted to cross-cutting
correlation and observability. API depends on application contracts, infrastructure implements
application ports, and domain depends on neither. Controllers never expose JPA entities. Use
constructor injection and avoid field injection or cross-module internal access.

## Design Decisions and Delivery Sequence

1. **Contract first**: Use the owner-approved OpenAPI contract as the baseline. POST
   uses `Idempotency-Key`; GET by public reference and paginated GET list are versioned under
   `/api/v1`. Use distinct request/response DTOs, 201 for new orders, 200 for identical retries,
   409 for key conflicts, and consistent Problem Details-style validation errors. The project
   owner approved rejection of unknown JSON properties with a 400 field violation (CHK006),
   post-trim reference validation in request bodies/headers/paths/queries (CHK007), and a safe
   503 after exhausted public-reference generation attempts (CHK020). The input schemas permit
   only surrounding ASCII spaces and horizontal tabs while constraining the trimmed core;
   other control characters are rejected. Public order references exclude slash and fit one URL
   segment, while external references may contain slash. Activation requests omit
   `serviceReference`, including explicit JSON null. Correlation-ID input accepts any value
   reaching the application and replaces invalid values. Each application-visible raw reference
   is at most 512 characters before normalization. Every HTTP 401 returns a Bearer challenge
   with only safe optional parameters. Contract tests cover these behaviors. Configure separate
   server/proxy request-size safeguards so oversized transport messages can be rejected before
   parsing without changing the application-level 512-character rule.
2. **Schema first**: Create V1 Flyway migration with unique constraints, conditional service
   reference check, UTC timestamps, and indexes in [data-model.md](./data-model.md). Hibernate
   validates schema; it does not create or mutate it.
3. **Domain and application**: Implement reference normalization, mandatory fields, service/order
   type rules, immutable creation, and idempotent comparison independently of Spring adapters.
   Expose application ports for persistence, transaction coordination, and time/reference
   generation. Foundation work creates only structural types and interfaces; domain rules and
   story-specific persistence behavior follow failing tests in their story phases.
4. **Persistence and concurrency**: Use JPA for mapping, retrieval, and filtering. A narrow
   PostgreSQL insert operation through JPA's `EntityManager` uses the idempotency unique index
   as arbiter. An explicit application transaction port is implemented by an infrastructure
   coordinator. Each insert attempt has its own READ COMMITTED transaction; a failed public-
   reference collision rolls back and ends that transaction before the next attempt. Only
   SQLSTATE 23505 for named constraint `uq_service_orders_order_reference` is retried; all other
   constraint failures follow their normal error path. The idempotency unique index is named
   `uq_service_orders_idempotency_reference`. Conflict resolution reads in a distinct READ
   COMMITTED statement after the losing insert settles. No check-then-insert or self-invoked
   transactional retry. The write transaction includes the order and key binding atomically.
   For pagination (I1), `OrderTransactionCoordinator` implements the read operation of
   `OrderTransactionPort` with a read-only PostgreSQL `REPEATABLE READ` transaction per page
   request. The list use case runs both the item and count queries inside that single operation,
   using the same transaction and database snapshot. Each later request starts a new snapshot.
   Three generated public-reference insertion attempts are allowed. If all collide,
   rollback leaves no order or idempotency binding and the response is 503; a later submission
   with the same key follows normal idempotency rules.
5. **Security**: Verify JWT signature, issuer, audience, and expiry. Map only the configured
   `roles` claim. POST requires `ORDER_OPERATOR`; GET accepts `ORDER_OPERATOR` or `ORDER_VIEWER`.
   A dual-role user has Operator privileges. Runtime security is never disabled for local use;
   tests use synthetic identities and test-scoped JWT support. The local issuer is Keycloak;
   realm roles and an access-token mapper produce the agreed `roles` claim and `som-api` audience.
   Configure Spring Security `AuthenticationEntryPoint` and `AccessDeniedHandler` for filter-
   chain failures; both emit safe Problem Details and the effective correlation ID, and 401
   includes a Bearer challenge without sensitive details.
6. **Operations**: Install and test the correlation-ID filter before security and API error
   response tests. Carry a validated/generated correlation ID in response and structured logs.
   Record low-cardinality metrics for new/replayed/conflicting submissions, HTTP failures,
   retrieval/search latency, and DB health. Do not log token, customer reference, idempotency
   reference, or full payload. Restrict Actuator and Swagger exposure by environment policy.
   Allowed correlation IDs contain 1–64 ASCII letters, digits, hyphen, underscore, or period;
   invalid or missing values are replaced without echoing the original. Log UTC time, level,
   operation, outcome, duration, and correlation ID. Propagate the ID to future outbound calls.
   Metrics use operation/outcome/status labels only, never identifiers or customer data.
7. **Verification**: Unit-test domain rules; run PostgreSQL/Flyway integration and concurrent
   retry tests using the approved 100-trial matrix; validate API and role matrix against
   OpenAPI; measure SC-004 with the approved synthetic workload. `.github/workflows/ci.yml`
   must run Java 21 Maven unit, API contract, architecture, security, PostgreSQL Testcontainers,
   and concurrency suites before change approval. A missing Docker daemon or skipped required
   suite fails CI rather than reporting a pass.

### Verification Coverage Matrix

| Layer | Required coverage | Trace |
|---|---|---|
| Domain/application unit | Mandatory fields, 512 raw boundary, reference normalization, activation/cancellation rules, immutable timestamps, canonical retry comparison, collision exhaustion outcome | FR-003–FR-007, FR-015–FR-016, FR-018–FR-019 |
| PostgreSQL integration | V1 Flyway migration, named constraints/indexes, UTC values, pagination snapshot with a separate matching insert committed between item and count queries and visible to the next request, approved 100-trial retry matrix including winner rollback and transaction retry boundaries | FR-004–FR-007, FR-010–FR-012, FR-015–FR-019; SC-002, SC-006 |
| REST and authorization | OpenAPI request/response variants, consistent 400/401/403/404/409/503 problems, filter-chain Problem responses with safe Bearer challenge, Operator/Viewer/dual/no-role matrix, cancellation detail, 512 raw boundary, trim and unknown-field rules | FR-001–FR-003, FR-008–FR-009, FR-013–FR-020 |
| API contract conformance | Published `/api/v1` description compared with the checked-in OpenAPI artifact, including security/error schemas and correlation-ID responses | FR-001, FR-006, FR-008–FR-013, FR-015–FR-020 |
| Performance | 1,000 synthetic orders, five concurrent users, specified retrieval/search request mix and p95 | SC-004 |

## Local Docker Compose Design

The implementation phase will add `compose.local.yaml`. It will define three services on one
private Compose network: `som-postgres`, `keycloak-postgres`, and `keycloak`. The Spring Boot API
runs on the Windows host during local development. The two PostgreSQL instances keep application
orders and Keycloak identity state isolated. No service uses a floating `latest` tag.

| Service | Pinned image | Host access | Persistent volume | Readiness |
|---|---|---|---|---|
| `som-postgres` | `postgres:18.7-bookworm` | `127.0.0.1:5433:5432` | `som_pgdata` at `/var/lib/postgresql` | `pg_isready` for app DB/user |
| `keycloak-postgres` | `postgres:18.7-bookworm` | None; private network only | `keycloak_pgdata` at `/var/lib/postgresql` | `pg_isready` for Keycloak DB/user |
| `keycloak` | `quay.io/keycloak/keycloak:26.8.4` | `127.0.0.1:8180:8080` | Identity state resides in `keycloak_pgdata` | HTTP 200 from internal management `/health/ready` on port 9000 |

Keycloak runs `start-dev` only in this loopback-bound local profile, with `KC_DB=postgres`,
`KC_HEALTH_ENABLED=true`, and `KC_METRICS_ENABLED=true`. The management port is not published.
The Keycloak image does not include `curl`, so its Compose health check must use the documented
Bash `/dev/tcp` request to the internal management endpoint or an equivalent tool that is
actually present in the pinned image. Compose waits for healthy databases before Keycloak
starts, and the host application starts only after Keycloak readiness is confirmed.

Compose requires `SOM_DB_NAME`, `SOM_DB_USER`, `SOM_DB_PASSWORD`, `KC_DB_NAME`, `KC_DB_USER`,
`KC_DB_PASSWORD`, `KC_BOOTSTRAP_ADMIN_USERNAME`, and `KC_BOOTSTRAP_ADMIN_PASSWORD` from a
developer-created, ignored `.env.local` or equivalent environment variables. Required
interpolations fail if unset. No credentials, token, or realm private key are committed. The
application reads its database URL/user/password and JWT issuer/audience from environment
configuration. The local issuer is `http://localhost:8180/realms/som-local`; the audience is
`som-api`. The host-only ports and HTTP issuer are for local development, not deployment.
The repository `.gitignore` now excludes root `.env.local` and `.env.*.local` files; actual
credential values remain outside tracked artifacts.

The `som-local` realm defines `ORDER_OPERATOR` and `ORDER_VIEWER` roles, a resource audience
`som-api`, a trusted access-token `roles` array mapper, and synthetic Operator, Viewer,
dual-role, and no-role identities. A local OIDC client obtains short-lived tokens through an
interactive authorization flow with PKCE; no password or token is embedded in scripts. The
implementation will add a repeatable realm import and idempotent local identity provisioning
script for the four synthetic role cases. Each setup run, including verification-only runs,
compares the persisted realm roles, client configuration, role mappers, audience mapping, and
PKCE settings with `config/keycloak/som-local-realm.json` before provisioning identities (D1).
On mismatch, exit nonzero and identify each affected setting and its expected value without
exposing secrets. Direct the developer to correct the affected settings in place and rerun
verification. Never automatically delete realms, users, credentials, or database volumes.
Read administrator and test-user credentials from untracked environment values at runtime.
Keep credentials and tokens out of logs and persistent storage. Verify issuer, audience, and
role claims for the synthetic identities before local API acceptance testing.

The host application binds to `127.0.0.1:8080` in the local profile. Local Swagger UI and its
OpenAPI document are loopback-only; API operations still require a valid Operator or Viewer
token. Deployed Swagger UI and OpenAPI endpoints are disabled by default and require explicit
reviewed enablement. Local Actuator exposes health to loopback and requires ORDER_OPERATOR for
metrics; deployed metrics remain protected and management ports are not public. Problem
responses do not echo
tokens, passwords, idempotency keys, customer references, or service references. These access
rules must be represented in security tests and the served contract.

PostgreSQL Testcontainers uses `postgres:18.7-bookworm` in isolated ephemeral databases and
applies Flyway V1; it must not reuse either Compose volume. The test suite checks unique keys,
rollback/conflict behavior, UTC values, and concurrent cross-user retries. `docker compose down`
preserves named volumes; deletion of volumes is a separate explicit reset operation.

## Checklist Reconciliation and Review Gates

The existing [40-item enterprise checklist](./checklists/enterprise.md) remains reviewer-owned.
Human requirements-quality review is a pre-implementation gate: reviewers assess wording and
mark only items they approve, or the project owner explicitly authorizes proceeding with
unchecked items when `$speckit-implement` prompts. Approval of design remediations does not
check checklist markers. The design resolves or makes explicit its key planning gaps:

- **CHK006**: Unknown JSON properties have an approved 400 field-violation policy. Request
  schemas and the spec now state it explicitly.
- **CHK007**: The approved trim-before-validation rule applies to input references. Raw input
  schemas allow only surrounding ASCII spaces and horizontal tabs, apply the approved 512-
  character raw maximum, and constrain the 1–64/1–128-character canonical core; normalized
  output schemas stay strict. Apply the same semantics at runtime and in contract tests.
- **CHK016**: A failed Flyway migration stops startup; no automatic `clean` or `repair` runs.
  Recovery requires diagnosing the failed version, preserving/backing up data, and a reviewed
  forward migration or restore before restart. See [data model](./data-model.md).
- **CHK020/CHK024**: The owner approved a 503 with no persisted order/key after three generated
  reference collisions. Concurrent outcomes and one-response page/count consistency are in the
  data model. Each page's rows and count share a read snapshot; separate page requests do not.
- **CHK027–CHK030**: Local documentation/Actuator exposure, correlation-ID syntax, safe logs,
  and low-cardinality metrics are defined in this plan and the contract.
- **CHK034–CHK037**: The quickstart states workload, readiness, environment ownership, and
  the Docker/Keycloak prerequisites.
- **CHK038–CHK039**: Requirement-to-design and success-criterion traceability are expanded in
  [data-model.md](./data-model.md) and [quickstart.md](./quickstart.md).

The project owner approved CHK006, CHK007, CHK020, the five final refinements, and all analysis
remediations on 2026-12-23; these decisions are now
part of [spec.md](./spec.md). The separate [40-item evidence review](./checklists/enterprise-review.md)
records supporting artifacts and remaining gaps without changing checklist markers. The rest
of the architecture and API contract are approved for task generation. Reviewer-owned checklist
items remain unchecked and implementation evidence is still required. The pre-implementation
review gate is distinct from the final implementation-evidence and release review.

## Local Infrastructure and Open Decisions

- Java 21 and Maven 3.9.8 are installed. The project owner reports Docker Desktop with Engine
  29.10.2 and Compose 5.8.1 installed and verified. This agent's current PowerShell session
  cannot resolve `docker` on PATH, so it did not independently run Compose or start containers.
  `psql`, `mvnw.cmd`, `pom.xml`, and `compose.local.yaml` are not present here; the last three are
  future implementation/configuration artifacts.
- The local identity-provider choice is now Keycloak 26.8.4 with a defined realm, audience, and
  role mapper. Deployment issuer/JWKS values remain environment-specific and must be supplied
  through configuration, not source constants or secrets.
- No production deployment topology, monitoring backend, or retention schedule is selected.
  The application can expose protected Actuator signals without choosing a metrics sink now.
  The approved spec binds an idempotency reference for the lifetime of its order record.
- Spring Boot/springdoc versions were checked against published compatibility documentation;
  local dependency resolution and end-to-end execution wait for implementation artifacts.

## Complexity Tracking

No constitution violations or approved exceptions are proposed.
