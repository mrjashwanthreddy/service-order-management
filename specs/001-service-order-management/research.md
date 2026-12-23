# Research: Initial Service Order Management

**Date**: 2026-12-23  
**Specification**: [spec.md](./spec.md)  
**Constitution**: 1.0.0

## Platform and dependency baseline

**Decision**: Target Java 21 and Spring Boot 4.2.0 with Maven 3.9.8 and a committed Maven Wrapper
configured for the same Maven line. Use Spring Boot dependency management; pin the Boot parent and
springdoc version, and verify their transitive dependencies before implementation. For Boot 4,
use `spring-boot-starter-webmvc` and `spring-boot-starter-security-oauth2-resource-server` rather
than their deprecated starter names. Use `spring-boot-starter-data-jpa`,
`spring-boot-starter-flyway`, `spring-boot-starter-validation`,
`spring-boot-starter-actuator`, and `springdoc-openapi-starter-webmvc-ui`.

**Rationale**: [Spring Boot 4.2.0 is a stable release](https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now/).
Its [system requirements](https://docs.spring.io/spring-boot/system-requirements.html) include
Java 21 and Maven 3.9.8. [springdoc 3.2.1](https://springdoc.org/index.html) documents Spring
Boot 4.2 compatibility and Swagger UI support. Version compatibility is documented, but the
project has no build yet, so dependency resolution has not been run locally. The current
[Spring Boot starter list](https://docs.spring.io/spring-boot/reference/using/build-systems.html)
identifies the preferred starter names.

**Alternatives considered**: Spring Boot 3.5.x would also support Java 21, but 4.2.0 is the
current stable release and avoids starting on an older major line. An unpinned latest version
would make builds less reproducible.

## Modular architecture

**Decision**: One Maven application and one deployable artifact, with a `serviceorder` feature
module divided into `domain`, `application`, `infrastructure`, and `api` packages. Domain types
have no Spring, JPA, or web imports. Application ports define storage and identity-independent
operations. Infrastructure implements persistence; API maps DTOs to use cases. Constructor
injection is required. Enforce package dependencies with an architecture test.

**Rationale**: This is the smallest modular monolith shape that preserves clean boundaries.

**Alternatives considered**: Separate deployable services and a multi-module Maven reactor add
deployment or build complexity without a second bounded context.

## Atomic idempotent creation

**Decision**: Use one `service_orders` table with unique constraints on `order_reference` and
`idempotency_reference`. Normalize references and validate the request before writing. Attempt a
single atomic PostgreSQL insert using `ON CONFLICT (idempotency_reference) DO NOTHING RETURNING`.
If no row is returned, issue a separate read statement for that idempotency reference after the
conflicting transaction has committed, compare canonical business fields, and return the existing
order or 409. The insertion belongs to one transaction at READ COMMITTED. A narrow native SQL
operation through JPA's `EntityManager` implements the insert; Spring Data JPA handles retrieval
and filtered search. An application transaction-coordination port delegates to an infrastructure
implementation so each insert attempt runs in a separate READ COMMITTED transaction. Only
SQLSTATE 23505 naming `uq_service_orders_order_reference` permits a public-reference retry;
that transaction is fully rolled back before the next attempt. All other integrity errors are
not public-reference retries. Never infer idempotency outcome from a pre-insert lookup.

**Rationale**: PostgreSQL's unique index arbitrates concurrent attempts. A separate read
statement after the insert attempt uses a fresh READ COMMITTED snapshot. This prevents duplicate
orders without relying on a race-prone check-then-insert. The DB constraint remains the final
guard; any generated order-reference collision fails safely and is retried with a new generated
reference in a new transaction, with a bounded attempt count. The post-conflict read is a
distinct READ COMMITTED statement with a fresh snapshot after unique-index arbitration.

**Alternatives considered**: A find-then-save sequence races under concurrency. Catching a JPA
flush constraint error inside the same transaction leaves the PostgreSQL transaction aborted.
Self-invoked proxy transaction methods would not provide the intended new attempt boundary.
An extra idempotency table would duplicate state for this one-operation module.

## Authentication and authorization

**Decision**: Use Spring Security OAuth2 resource server with JWT validation against a configured
issuer and audience. Map an explicit `roles` claim to `ORDER_OPERATOR` and `ORDER_VIEWER` authorities;
do not infer roles from untrusted request data. POST requires Operator. GET requires either role.
Dual-role users have Operator capability. Invalid or absent tokens return 401; valid tokens
without a permitted role return 403. Configure an `AuthenticationEntryPoint` for filter-chain
401s and an `AccessDeniedHandler` for filter-chain 403s; both return safe Problem Details and the
effective correlation ID. A 401 carries a Bearer challenge with optional safe standards-
compliant parameters and no token, credentials, customer data, or order details. The correlation
filter runs before these handlers. Swagger UI and API docs require an authorized development
or operations context in deployed environments; production exposure is configurable and off by
default. Health exposure is limited; metrics endpoints are restricted.

**Rationale**: The [Spring Security JWT resource-server guidance](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)
supports issuer/JWK validation. This retains authentication in all application profiles.

**Alternatives considered**: HTTP basic credentials or a development-only permit-all filter
would weaken the security contract. The local identity provider is now specified as Keycloak;
its HTTP development mode remains bound to loopback and is not a production deployment pattern.

## Local Compose images and identity provider

**Decision**: The future local Compose definition will pin application and Keycloak database
services to `postgres:18.7-bookworm`, and Keycloak to
`quay.io/keycloak/keycloak:26.8.4`. Use separate PostgreSQL volumes for order and identity data.
Bind only the application database (`127.0.0.1:5433`) and Keycloak HTTP
(`127.0.0.1:8180`) to the host. Keep the Keycloak database and management port on the private
Compose network. The Spring Boot application runs on the host for local development.

**Rationale**: [PostgreSQL 18.7 is a supported release](https://www.postgresql.org/support/versioning/),
and the [official image lists the exact 18.7-bookworm tag](https://hub.docker.com/_/postgres).
The image's PostgreSQL 18 volume target is `/var/lib/postgresql`, so mounting the old
`/var/lib/postgresql/data` target would be wrong. [Keycloak 26.8.4 was released on 2026-12-21](https://www.keycloak.org/2026/12/keycloak-2684-released),
and [Keycloak supports PostgreSQL 18.x](https://www.keycloak.org/server/db). Keycloak
[container guidance](https://www.keycloak.org/server/containers) supports local `start-dev`,
while its [health guide](https://www.keycloak.org/server/health) locates readiness at management
port 9000 and notes that the image lacks `curl`.

**Alternatives considered**: An unpinned `latest` tag would permit unreviewed upgrades. One
shared PostgreSQL container could host both databases, but separate services and volumes make
data ownership, health, reset, and upgrade paths clearer for this learning project. Keycloak's
embedded development database would not give persistent, isolated identity state.

**Configuration decision**: `som-local` realm roles are `ORDER_OPERATOR` and `ORDER_VIEWER`.
An explicit access-token mapper emits the trusted `roles` array, and an audience mapper includes
`som-api`. Four synthetic identities cover Operator, Viewer, dual-role, and no-role cases.
Credentials come from required untracked environment values; a repeatable realm import and
idempotent local identity provisioning script establish four synthetic role cases without
writing credentials or tokens. A separate verification command checks issuer, audience, and
role claims without persisting tokens. The API validates issuer, audience, signature, and expiry in local and
deployed profiles. Interactive OIDC authorization with PKCE supplies short-lived local tokens.
The Compose definition will use required-value interpolation, health checks, and
`depends_on: condition: service_healthy`; [Docker documents](https://docs.docker.com/compose/how-tos/startup-order/)
that service start alone does not mean readiness. The quickstart uses
[`up --wait`](https://docs.docker.com/reference/cli/docker/compose/up) so it returns after
services are running or healthy. Compose `down` retains named volumes.

**Alternatives considered**: Keycloak default role placement alone may not match the API's
configured `roles` claim; the explicit mapper avoids an implicit claim-shape assumption.
Static tokens and disabled authentication would contradict the constitution.

## Checklist-driven API and operations decisions

**Decision**: Input references are normalized before length/character validation, as approved
in the spec. Only surrounding ASCII spaces and horizontal tabs are trimmed; other control
characters are rejected. The OpenAPI raw-input schemas allow only that surrounding whitespace,
apply the owner-approved 512-character raw `maxLength`, and constrain the trimmed core;
normalized output schemas retain strict canonical constraints. Unknown JSON members are rejected
with HTTP 400 and a field-specific Problem
response. The owner-approved application-visible raw maximum is 512 characters per supplied
reference before normalization; longer inputs receive 400. Server/proxy message-size safeguards
are separate and may reject an oversized transport message before application parsing. After
three generated public-reference collisions, the API returns 503 with no order
or idempotency binding. The project owner approved all three decisions on 2026-12-23, and they
are recorded as FR-016, FR-018, and FR-019 in the specification.

**Rationale**: A schema constraint evaluated before normalization would conflict with the
business requirement. Explicitly separating raw input from normalized output makes the
behavior reviewable while preserving the approved rule.

**Alternatives considered**: Rejecting surrounding whitespace would contradict the approved
business rule. Accepting unknown request members silently could mask caller mistakes. Treating
the rare generated-reference collision as an idempotency conflict would misstate retry safety.

**Project owner refinement (2026-12-23)**: Activation JSON omits `serviceReference`; explicit
null is invalid. Public order references are generated from URL-safe characters without slash,
while external customer, service, and idempotency references may contain slash. An optional
correlation-ID header has an unconstrained request schema because invalid values received by
the application are replaced; the response schema describes the safe effective value. Every
401 response includes a Bearer challenge; safe standards-compliant parameters are permitted.
These are approved design decisions, with
no blocking issue for task generation. Transport-level malformed headers can be rejected
before the application receives them.

**Decision**: A single page response reads rows and count in one read-only REPEATABLE READ
snapshot. Between requests, each page uses a new snapshot and can shift when orders arrive.
Invalid/missing correlation IDs are replaced; accepted IDs use 1–64 ASCII letters, digits,
hyphen, underscore, or period. Structured logs and metrics use low-cardinality operation and
outcome labels and omit token, customer, service, and idempotency values. Local Swagger UI and
OpenAPI documentation are loopback-only; API operations still require roles. Production
documentation is disabled by default. Local health is loopback-only and local metrics require
ORDER_OPERATOR; deployed metrics remain protected.

**Rationale**: This resolves checklist ambiguities about within-response consistency,
correlation syntax, and protected operational surfaces without adding new business operations.

**Alternatives considered**: Independent item/count queries can produce internally inconsistent
pages under concurrent inserts. Echoing invalid correlation IDs or attaching references to
metrics can disclose data and create unbounded cardinality.

## Persistence and schema evolution

**Decision**: Use PostgreSQL `timestamptz` for UTC instants, generated UUID primary keys, and a
separate URL-safe public order reference (`SO-` plus UUID v4 hex). Store canonical customer and
service references and idempotency reference with case-sensitive uniqueness. Use Flyway SQL
migrations for tables, checks, and indexes; configure Hibernate schema validation, not DDL
creation or update. Include `flyway-database-postgresql` with the Spring Boot Flyway starter as
documented in [Spring Boot database initialization](https://docs.spring.io/spring-boot/how-to/data-initialization.html).

**Rationale**: The database owns uniqueness and domain shape invariants. `timestamptz` records
instants regardless of client timezone; API timestamps are rendered as UTC ISO 8601.

**Alternatives considered**: Application-only uniqueness is unsafe. Database-generated order
references would complicate returning a stable public identifier, while UUID v4 hex fits the
approved character and length rules.

## API and pagination

**Decision**: Publish [OpenAPI](./contracts/service-orders.openapi.yaml) before implementation.
Use `/api/v1/service-orders`, a required `Idempotency-Key` header for POST, distinct activation
and cancellation request/response DTO variants, and Problem Details-style errors. Page numbers
are 1-based; page size defaults
to 20 and is capped at 100. Sort by `createdAt DESC, orderReference DESC`, with exact AND filters.
Each page is a current read, not a snapshot across requests.

**Rationale**: These choices mirror the approved specification and yield deterministic pagination
while the set is unchanged.

**Alternatives considered**: Cursor pagination could mitigate shifting pages under inserts but
is more complex and is not required by the approved behavior. Exposing JPA entities would couple
the API to persistence.

## Tests and observability

**Decision**: Use JUnit and Mockito for domain/application unit tests; Spring test support for
API/security tests; PostgreSQL Testcontainers with `postgres:18.7-bookworm` for Flyway, JPA, and
concurrency integration tests. These isolated containers do not use Compose volumes. Use
contract conformance checks against the
OpenAPI artifact. Measure SC-004 with 1,000 synthetic rows and five concurrent clients, recording
the sample and p95. Use structured JSON logs, a validated/generated correlation ID, and Actuator
metrics for submission outcomes, conflict rate, retrieval/search latency, and database health.
Never use customer reference, idempotency key, token, or order detail as a metric label.
The approved SC-002 trial matrix is 20 same-operator identical, 20 different-payload conflict,
20 cross-operator identical, 20 concurrent (10 identical and 10 conflicting), and 20 winner-
rollback trials. Java 21 Maven CI must run all applicable unit, API contract, architecture,
security, and PostgreSQL Testcontainers suites; a skipped required suite or missing Docker
connection fails CI. Foundation work may create structural types, while behavioral rules and
story-specific adapters follow failing tests.

**Rationale**: [Spring Boot supports Testcontainers](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
and [Actuator metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html).
The layers verify behavior, PostgreSQL-specific concurrency, and the public contract.

**Alternatives considered**: H2 would not test PostgreSQL uniqueness or Flyway behavior.
Replacing security tests with disabled filters would miss authorization regressions.

## Local infrastructure and decisions remaining before implementation

- Present: Java 21 JDK and Maven 3.9.8 commands. The project owner reports Docker Engine
  29.10.2 and Docker Compose 5.8.1 installed and verified. This agent's PowerShell session does
  not currently resolve `docker`, so local container readiness was not independently checked.
- Absent from the repository: `mvnw.cmd`, `pom.xml`, and `compose.local.yaml`. These are future
  implementation/configuration artifacts. The local developer must make Docker CLI available
  before following the quickstart.
- The local issuer/claim design is specified above. For deployed environments, issuer, audience,
  JWKS, and credentials remain external configuration and must not be hardcoded.
- No application dependency resolution, database migration, API startup, or performance run was
  possible yet because application source and build files do not exist.
