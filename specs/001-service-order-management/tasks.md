# Tasks: Initial Service Order Management

**Input**: [spec.md](./spec.md), [plan.md](./plan.md), [research.md](./research.md), [data-model.md](./data-model.md), [OpenAPI contract](./contracts/service-orders.openapi.yaml), [quickstart.md](./quickstart.md), and constitution v1.0.0. The project owner approved architecture/API design and analysis remediations C1/S1–S4/G1/C2/T1–T2/D1–D3 on 2026-12-23. The 40-item [enterprise checklist](./checklists/enterprise.md) remains reviewer-owned and unchecked.

**Tests**: Required by constitution principle VI. Write story tests before their implementing tasks and confirm they fail for the missing behavior. Use synthetic fixtures only.

**Path convention**: Paths are relative to the repository root. `src/main/java/com/telecom/som` is the planned Java package root. Each task has a verifiable artifact or behavior. FR, SC, and US identifiers refer to [spec.md](./spec.md).

## Phase 1: Project setup

**Goal**: Establish a reproducible Java 21, Spring Boot, Maven project and safe configuration baseline. No business behavior is implemented in this phase.

**Checkpoint**: Human requirements-quality review is addressed before any implementation task. Then `mvnw.cmd --version` and a compile of the skeleton succeed; ignored secret files remain untracked.

- [ ] T001 Have a human reviewer assess `specs/001-service-order-management/checklists/enterprise.md` before implementation, or obtain explicit project-owner authorization to proceed with unchecked items when `$speckit-implement` prompts; preserve every reviewer-owned marker unless that reviewer changes it (FR-001–FR-020; SC-001–SC-006; CHK001–CHK040; G1 pre-implementation gate).

- [ ] T002 Create `pom.xml` with Java 21, pinned approved Spring Boot baseline, Spring Web MVC, Security resource server, JPA, PostgreSQL, Flyway, Validation, Actuator, springdoc OpenAPI, JUnit/Mockito, Testcontainers and compatible test plugins; verify dependency resolution (FR-001–FR-020; US1–US3).
- [ ] T003 Add Maven Wrapper scripts and pinned wrapper metadata in `mvnw`, `mvnw.cmd`, and `.mvn/wrapper/maven-wrapper.properties`; verify the wrapper uses the project build (FR-001–FR-020; US1–US3; depends on T002).
- [ ] T004 Add Spring Boot entry point and create package boundaries in `src/main/java/com/telecom/som/ServiceOrderManagementApplication.java` and `src/main/java/com/telecom/som/serviceorder/package-info.java`; retain domain, application, infrastructure, and API separation (FR-001–FR-020; US1–US3; depends on T002).
- [ ] T005 [P] Configure external database/JWT values, UTC serialization, Hibernate `validate`, profile-specific loopback exposure, and separate bounded HTTP body/header safeguards with headroom for every valid 512-character reference in `src/main/resources/application.yml` and `src/main/resources/application-local.yml`; fail startup on missing required values (FR-005, FR-013–FR-014, FR-016; SC-005; D3).
- [ ] T006 [P] Extend `.gitignore` for `.env.local`, local tokens, build output, IDE files, and test reports; verify representative secret paths are ignored (FR-014; SC-005).
- [ ] T007 [P] Define secret-free required variable names and local defaults only in `.env.local.example`; do not include passwords, private keys, or real customer data (FR-013–FR-014; SC-005).
- [ ] T008 Configure Surefire and Failsafe test separation in `pom.xml`, with integration tests included by `verify` and no silent Testcontainers skip (FR-003–FR-020; SC-001–SC-006; depends on T002).
- [ ] T009 Record build, wrapper, and secret setup prerequisites in `README.md`; identify constitution v1.0.0 and the owner-approved contract as implementation baselines (FR-001–FR-020; US1–US3; depends on T003, T005–T008).

## Phase 2: Infrastructure and foundations

**Goal**: Provide repeatable local infrastructure, schema, domain boundary, JWT security, and common error responses needed by every story.

**Checkpoint**: Compose config validates with developer-supplied environment values; Flyway and Hibernate validate against ephemeral PostgreSQL; JWT and 401/403 behavior work in tests. Complete this phase before story implementation.

- [ ] T010 Create `compose.local.yaml` with pinned `postgres:18.7-bookworm` for separate application and Keycloak databases and `quay.io/keycloak/keycloak:26.8.4`; use required environment interpolation, private network, loopback host bindings, named volumes at `/var/lib/postgresql`, health checks, and health-gated Keycloak startup (FR-013–FR-014; SC-005; depends on T007).
- [ ] T011 [P] Define repeatable `som-local` realm, `som-api` audience, trusted `roles` claim, `ORDER_OPERATOR`/`ORDER_VIEWER` roles, and PKCE client in `config/keycloak/som-local-realm.json`; include no credentials or synthetic user passwords (FR-013–FR-014; SC-005).
- [ ] T012 Connect Keycloak realm import to `compose.local.yaml` using `config/keycloak/som-local-realm.json`; preserve persistent realm state on normal shutdown (FR-013; SC-005; depends on T010–T011).
- [ ] T013 Implement idempotent synthetic Operator, Viewer, dual-role, and no-role provisioning in `scripts/local/setup-keycloak-identities.ps1`. On every setup run, including `-VerifyOnly`, compare the persisted roles, OIDC client configuration, role mappers, `som-api` audience mapping, and PKCE settings against `config/keycloak/som-local-realm.json` before provisioning. On drift, exit nonzero with safe setting-level diagnostics and instructions to correct the settings in place and rerun verification. Never automatically delete realms, users, credentials, or database volumes. Verify issuer/audience/role claims using transient tokens and read secrets only from untracked runtime values (FR-013–FR-014; SC-005; D1; depends on T011–T012).
- [ ] T014 [P] Create a PostgreSQL Testcontainers fixture with pinned image and dynamic Spring properties in `src/test/java/com/telecom/som/support/PostgresIntegrationTest.java`; fail clearly when Docker is unavailable (FR-004–FR-012; SC-001–SC-004).
- [ ] T015 Write failing Flyway migration and database constraint integration checks in `src/test/java/com/telecom/som/serviceorder/infrastructure/persistence/ServiceOrderSchemaIT.java`, including a failed migration startup and preservation/recovery procedure (FR-004–FR-007, FR-015–FR-016; SC-001–SC-003; CHK016 follow-up; S1; depends on T014).
- [ ] T016 Create `src/main/resources/db/migration/V1__create_service_orders.sql` for the `service_orders` table, UUID primary key, required columns, conditional service reference, enum checks, timestamp ordering, and explicitly named unique constraints `uq_service_orders_order_reference` and `uq_service_orders_idempotency_reference`; implement canonical `data-model.md` `ServiceOrder.id`, `ServiceOrder.order_reference`, `ServiceOrder.idempotency_reference`, `ServiceOrder.customer_reference`, `ServiceOrder.service_type`, `ServiceOrder.order_type`, `ServiceOrder.service_reference`, `ServiceOrder.status`, `ServiceOrder.created_at`, and `ServiceOrder.updated_at` (FR-004–FR-007, FR-015–FR-016; SC-001–SC-003; S1/S4; depends on T002, T015).
- [ ] T017 Add ordered lookup/list/search indexes to `src/main/resources/db/migration/V1__create_service_orders.sql` for exact order reference, customer reference, type/status, and `(created_at DESC, order_reference DESC)` (FR-008, FR-010–FR-012; SC-004, SC-006; depends on T016).
- [ ] T018 [P] Create only framework-free aggregate and enum structural types in `src/main/java/com/telecom/som/serviceorder/domain/ServiceOrder.java`; defer all validation, creation, and comparison behavior until the failing US1 tests and T037 (FR-002–FR-005, FR-015–FR-016; SC-001, SC-003; S1).
- [ ] T019 [P] Define structural create/find/search, clock, reference-generator, and transaction-coordination interfaces in `src/main/java/com/telecom/som/serviceorder/application/ServiceOrderRepositoryPort.java`, `src/main/java/com/telecom/som/serviceorder/application/OrderCreationPorts.java`, and `src/main/java/com/telecom/som/serviceorder/application/OrderTransactionPort.java`; leave implementation until story tests (FR-001, FR-006–FR-012, FR-019; SC-001, SC-002, SC-006; S4).
- [ ] T020 Map the aggregate through a persistence-only entity in `src/main/java/com/telecom/som/serviceorder/infrastructure/persistence/ServiceOrderJpaEntity.java`, keeping domain free of JPA annotations and Hibernate DDL disabled (FR-004–FR-005, FR-008, FR-010; SC-001, SC-006; depends on T016, T018).
- [ ] T021 Create only Spring Data JPA repository declarations and adapter structure in `src/main/java/com/telecom/som/serviceorder/infrastructure/persistence/ServiceOrderJpaRepository.java` and `src/main/java/com/telecom/som/serviceorder/infrastructure/persistence/ServiceOrderRepositoryAdapter.java`; defer lookup/search behavior until US2/US3 tests (FR-008, FR-010–FR-011; SC-004, SC-006; S1; depends on T019–T020).
- [ ] T022 [P] Write failing valid/invalid/absent correlation-ID tests in `src/test/java/com/telecom/som/shared/CorrelationIdFilterTest.java`, including response header, MDC cleanup, no invalid-value echo, and security-filter 401/403 propagation (FR-020; SC-005; T2).
- [ ] T023 Implement safe `X-Correlation-ID` acceptance/replacement, response propagation, and MDC cleanup before Spring Security in `src/main/java/com/telecom/som/shared/CorrelationIdFilter.java`; invalid or absent values reaching the application get generated safe IDs (FR-020; SC-005; S2; depends on T022).
- [ ] T024 Write failing full-filter-chain JWT and role tests in `src/test/java/com/telecom/som/serviceorder/api/SecurityContractTest.java` using a synthetic secured test endpoint; cover Operator, Viewer, dual-role, no-role, missing/expired/malformed JWT, safe 401/403 Problem bodies, effective correlation IDs, and Bearer challenges with optional safe parameters (FR-013, FR-020; SC-005; S3/C2; depends on T023).
- [ ] T025 Configure JWT issuer, audience, signature, expiry, trusted roles-claim mapping, and secured operation policy in `src/main/java/com/telecom/som/serviceorder/infrastructure/security/JwtSecurityConfig.java`; grant dual-role users Operator access and keep authentication active in every runtime profile (FR-013; SC-005; depends on T024).
- [ ] T026 Write failing MVC error and strict JSON tests with a synthetic secured fixture controller in `src/test/java/com/telecom/som/serviceorder/api/ApiFoundationContractTest.java`; cover 400/404/409/503 Problem shapes, field-only violations for unknown properties, effective correlation ID, and no sensitive values (FR-003, FR-009, FR-014, FR-018–FR-020; SC-003, SC-005; S1; depends on T023–T025).
- [ ] T027 Implement MVC validation and application-error Problem responses in `src/main/java/com/telecom/som/serviceorder/api/ApiExceptionHandler.java`; use the effective correlation ID, field names without sensitive values, and consistent 400/404/409/503 shapes (FR-003, FR-009, FR-014, FR-018–FR-020; SC-003, SC-005; depends on T026).
- [ ] T028 Implement Spring Security `AuthenticationEntryPoint` and `AccessDeniedHandler` in `src/main/java/com/telecom/som/serviceorder/infrastructure/security/ApiSecurityErrorHandlers.java`; register them in `JwtSecurityConfig.java` for safe 401/403 Problem bodies and effective correlation IDs, with safe Bearer challenge on every 401 (FR-013–FR-014, FR-020; SC-005; S3/C2; depends on T024–T025, T027).
- [ ] T029 Configure strict unknown-property deserialization and common request validation in `src/main/java/com/telecom/som/serviceorder/api/JsonApiConfig.java`, returning a 400 field violation for an unknown JSON member (FR-003, FR-018; SC-003; depends on T026, T027).
- [ ] T030 Verify local Compose health, retained volumes, Keycloak issuer/audience/role claims, and env-only secrets using `specs/001-service-order-management/quickstart.md`. Verify that healthy persisted settings pass on rerun, drift in persisted roles, client settings, mappers, audience, or PKCE fails with actionable diagnostics and preserves state, and verification passes after an in-place correction. If sandbox Docker access is blocked, record manual verification as pending (FR-013–FR-014; SC-005; D1; CHK012/CHK036/CHK037 follow-up; depends on T010–T013).

## Phase 3: User Story 1 — Submit a service order (P1, MVP)

**Goal**: An Operator submits an activation or cancellation order and receives exactly one durable order per module-wide idempotency key.

**Independent test**: With the foundational schema and a synthetic Operator JWT, POST each supported service/order combination. Assert 201/SUBMITTED/UTC timestamps; identical cross-user retries return 200 and the original order; changed payloads return 409; invalid input returns 400; concurrent submissions create one row; exhausted public-reference retries return 503 with no row or key binding. Viewer POST returns 403.

### Tests first

- [ ] T031 [P] [US1] Write failing domain tests in `src/test/java/com/telecom/som/serviceorder/domain/ServiceOrderValidationTest.java` for all four combinations, cancellation reference required, activation omission, ASCII space/tab trim, other controls rejected, case-sensitive canonical comparison, and UTC creation timestamps (FR-002–FR-005, FR-015–FR-016; SC-001, SC-003; depends on T018).
- [ ] T032 [P] [US1] Write failing POST contract tests in `src/test/java/com/telecom/som/serviceorder/api/CreateOrderContractTest.java` for OpenAPI variants, explicit-null activation rejection, `Idempotency-Key`, 201/200/400/409/503, strict unknown fields, URL-safe reference, role matrix, and application-visible raw reference boundaries at 512/513 characters (FR-001–FR-004, FR-006–FR-007, FR-013, FR-015–FR-019; SC-001–SC-003, SC-005; D3).
- [ ] T033 [P] [US1] Write failing reproducible 100-trial matrix in `src/test/java/com/telecom/som/serviceorder/infrastructure/persistence/ConcurrentSubmissionIT.java`: 20 same-operator identical, 20 different-payload conflict, 20 cross-operator identical, 20 concurrent (10 identical/10 conflicting), and 20 winner-rollback trials; assert one durable row/key, unchanged timestamps, and recorded seed (FR-006–FR-007; SC-002; T1).
- [ ] T034 [P] [US1] Write failing `src/test/java/com/telecom/som/serviceorder/infrastructure/persistence/OrderReferenceCollisionIT.java` tests for three attempts, rollback before each retry, 503/no partial persistence, later same-key retry, and non-retry of unrelated constraint failures (FR-004, FR-019; SC-001, SC-002; S4).
- [ ] T035 [P] [US1] Write failing application unit tests in `src/test/java/com/telecom/som/serviceorder/application/CreateServiceOrderUseCaseTest.java` for canonical comparison, transaction-coordinator calls, rollback/collision sequencing, and no duplicate creation (FR-006–FR-007, FR-019; SC-002; S1).

### Implementation

- [ ] T036 [US1] Implement 512-character untrimmed boundary before ASCII space/tab trim, external canonical reference validation, and strict public reference validation in `src/main/java/com/telecom/som/serviceorder/domain/ReferenceRules.java`; follow `data-model.md` `ServiceOrder.customer_reference`, `ServiceOrder.service_reference`, `ServiceOrder.idempotency_reference`, and `ServiceOrder.order_reference` (FR-003, FR-016; SC-003; D3; depends on T031–T032).
- [ ] T037 [US1] Implement activation/cancellation field rules, canonical retry payload comparison, SUBMITTED status, and one UTC creation instant in `src/main/java/com/telecom/som/serviceorder/domain/ServiceOrder.java`; follow `data-model.md` `ServiceOrder.service_type`, `ServiceOrder.order_type`, `ServiceOrder.service_reference`, `ServiceOrder.status`, `ServiceOrder.created_at`, and `ServiceOrder.updated_at` (FR-002–FR-005, FR-006, FR-015; SC-001–SC-003; depends on T018, T031, T036).
- [ ] T038 [US1] Implement `SO-` plus UUID v4 hex public reference and injectable clock adapters in `src/main/java/com/telecom/som/serviceorder/infrastructure/OrderCreationAdapters.java`; keep generated references slash-free and deterministic in tests (FR-004–FR-005, FR-016; SC-001; depends on T019, T036).
- [ ] T039 [US1] Implement `OrderTransactionPort` with an infrastructure transaction coordinator in `src/main/java/com/telecom/som/serviceorder/infrastructure/persistence/OrderTransactionCoordinator.java`; start a distinct READ COMMITTED transaction per insert attempt, finish rollback before retry, and run a separate fresh-snapshot conflict read without self-invoked transaction methods (FR-006–FR-007, FR-019; SC-002; S4; depends on T019, T033–T034, T035).
- [ ] T040 [US1] Implement PostgreSQL `INSERT ... ON CONFLICT (idempotency_reference) DO NOTHING RETURNING` through `EntityManager` in `src/main/java/com/telecom/som/serviceorder/infrastructure/persistence/AtomicOrderInsertAdapter.java`; classify only SQLSTATE 23505 for `uq_service_orders_order_reference` as a retryable public-reference collision, with no check-then-insert (FR-004, FR-006–FR-007, FR-019; SC-002; S4; depends on T016, T019–T020, T033–T034, T039).
- [ ] T041 [US1] Use `OrderTransactionPort` in `src/main/java/com/telecom/som/serviceorder/application/CreateServiceOrderUseCase.java` for a separate READ COMMITTED conflict read after a losing insert and at most three fully isolated public-reference insert attempts; return original for identical canonical payload, conflict for changed payload, and safe unavailable outcome after exhaustion (FR-006–FR-007, FR-019; SC-002; S4; depends on T037–T038, T040, T035, T039).
- [ ] T042 [US1] Define disjoint activation/cancellation request and response DTOs in `src/main/java/com/telecom/som/serviceorder/api/ServiceOrderDtos.java`; reject activation `serviceReference` even when JSON null, require it on cancellation, and omit it from activation output (FR-001–FR-003, FR-015, FR-017–FR-018; SC-001, SC-003; depends on T029, T036–T037).
- [ ] T043 [US1] Implement `/api/v1/service-orders` POST, required idempotency header, Location, result mapping, and Operator authorization in `src/main/java/com/telecom/som/serviceorder/api/ServiceOrderController.java` (FR-001, FR-004, FR-006–FR-007, FR-013, FR-019; SC-001, SC-002, SC-005; depends on T024, T027, T029, T028, T041–T042).
- [ ] T044 [US1] Run and resolve POST API, domain, PostgreSQL concurrency, and collision tests from `src/test/java/com/telecom/som/serviceorder/api/CreateOrderContractTest.java` and `src/test/java/com/telecom/som/serviceorder/infrastructure/persistence/ConcurrentSubmissionIT.java`; record synthetic evidence for SC-001–SC-003 (FR-001–FR-007, FR-015–FR-019; SC-001–SC-003; depends on T031–T038, T040–T043).

## Phase 4: User Story 2 — Retrieve an order (P2)

**Goal**: An authorized Operator or Viewer retrieves one order by its public reference.

**Independent test**: Seed a synthetic order directly through the repository fixture, then GET by reference with Operator and Viewer JWTs. Assert correct variant and UTC timestamps, 404 for unknown well-formed reference, 400 for invalid reference, 401 with Bearer challenge without JWT, and 403 for no-role JWT.

### Tests first

- [ ] T045 [P] [US2] Write failing GET detail contract and authorization tests in `src/test/java/com/telecom/som/serviceorder/api/GetOrderContractTest.java`, including cancellation `serviceReference`, activation omission, raw supplied public-reference boundaries at 512/513 characters, 400/401/403/404, effective correlation IDs, and safe Bearer challenge (FR-008–FR-009, FR-013, FR-016–FR-017, FR-020; SC-005; D3).
- [ ] T046 [P] [US2] Write PostgreSQL direct lookup and UTC timestamp tests in `src/test/java/com/telecom/som/serviceorder/infrastructure/persistence/OrderLookupIT.java` using synthetic seeded rows (FR-005, FR-008–FR-009; SC-001).

### Implementation

- [ ] T047 [US2] Implement exact public-reference lookup through `src/main/java/com/telecom/som/serviceorder/infrastructure/persistence/ServiceOrderJpaRepository.java` and map the persistence entity back to the domain (FR-008; depends on T021, T046).
- [ ] T048 [US2] Implement read-only find use case and not-found outcome in `src/main/java/com/telecom/som/serviceorder/application/GetServiceOrderUseCase.java` (FR-008–FR-009; depends on T047).
- [ ] T049 [US2] Add GET `/api/v1/service-orders/{orderReference}` to `src/main/java/com/telecom/som/serviceorder/api/ServiceOrderController.java`, validate slash-free path reference, map 404 Problem, and allow Operator or Viewer (FR-008–FR-009, FR-013, FR-016–FR-017; SC-005; depends on T045, T048).
- [ ] T050 [US2] Run `src/test/java/com/telecom/som/serviceorder/api/GetOrderContractTest.java` and `src/test/java/com/telecom/som/serviceorder/infrastructure/persistence/OrderLookupIT.java`; record response variant, status, role, and Bearer-header evidence (FR-008–FR-009, FR-013, FR-017; SC-005; depends on T045–T049).

## Phase 5: User Story 3 — List and search orders (P3)

**Goal**: An authorized Operator or Viewer lists orders and applies exact filters with stable order for an unchanged set.

**Independent test**: Seed synthetic rows independently. Check 1-based pages, default/max size, exact case-sensitive AND filters, descending creation/reference order, correct totalElements from the same read snapshot, empty out-of-range page, stable adjacent pages for an unchanged set, and documented shifts after an intervening insert.

### Tests first

- [ ] T051 [P] [US3] Write failing list/search API contract tests in `src/test/java/com/telecom/som/serviceorder/api/ListOrdersContractTest.java` for filters, pagination, response variants, invalid parameters, 512/513-character raw reference boundaries, and Operator/Viewer/no-role/missing-token access (FR-010–FR-013, FR-016–FR-017; SC-005–SC-006; D3).
- [ ] T052 [P] [US3] Write failing PostgreSQL page/count snapshot and sorting tests in `src/test/java/com/telecom/som/serviceorder/infrastructure/persistence/OrderSearchIT.java`. Exercise the production list flow with a page that executes both queries. After the item query returns and before the count query begins, use deterministic synchronization to commit a new matching order in a separate transaction. Assert the original items and `totalElements` reflect the pre-insert snapshot. Request the page again and assert the new order is visible and `totalElements` has increased by one. Retain the unchanged-set sorting and pagination checks (FR-010–FR-012; SC-006; I1; depends on T014).
- [ ] T053 [P] [US3] Write failing application tests for page translation and filter composition in `src/test/java/com/telecom/som/serviceorder/application/ListServiceOrdersUseCaseTest.java` (FR-010–FR-012; SC-006; S1).

### Implementation

- [ ] T054 [US3] Implement exact case-sensitive AND predicates and indexed descending sort in `src/main/java/com/telecom/som/serviceorder/infrastructure/persistence/ServiceOrderSearchAdapter.java` (FR-010–FR-011; SC-004, SC-006; depends on T017, T021, T052).
- [ ] T072 [US3] Implement the `OrderTransactionPort` read operation in `src/main/java/com/telecom/som/serviceorder/infrastructure/persistence/OrderTransactionCoordinator.java`. Start a read-only PostgreSQL `REPEATABLE READ` transaction for each page request and run the supplied work on that transaction and snapshot without inheriting a caller's weaker isolation. Close the transaction before the next request (FR-010–FR-012; SC-006; I1; depends on T019, T039, T052).
- [ ] T055 [US3] Wrap the page item and count queries in a single call to the `OrderTransactionPort` read operation from `src/main/java/com/telecom/som/serviceorder/application/ListServiceOrdersUseCase.java`. Both queries must join the transaction started by the infrastructure coordinator (FR-010–FR-012; SC-006; I1; depends on T053–T054, T072).
- [ ] T056 [US3] Define 1-based page/size and optional filter DTOs with default 20 and maximum 100 in `src/main/java/com/telecom/som/serviceorder/api/ServiceOrderSearchRequest.java`; validate external versus public-reference character rules (FR-010–FR-012, FR-016; SC-006; depends on T036).
- [ ] T057 [US3] Add GET `/api/v1/service-orders` to `src/main/java/com/telecom/som/serviceorder/api/ServiceOrderController.java`, with page response, count, filters, and Operator/Viewer authorization (FR-010–FR-013, FR-017; SC-005–SC-006; depends on T051, T055–T056).
- [ ] T058 [US3] Run `src/test/java/com/telecom/som/serviceorder/api/ListOrdersContractTest.java` and `src/test/java/com/telecom/som/serviceorder/infrastructure/persistence/OrderSearchIT.java`. Record evidence that the intervening commit is excluded from the original page and count and visible on the next request (FR-010–FR-012; SC-006; I1; depends on T051–T057, T072).

## Phase 6: Cross-cutting quality

**Goal**: Complete observability, contract conformance, architecture and performance evidence, and operational documentation before release review.

**Checkpoint**: `mvnw.cmd verify`, Java 21 Maven CI, and SC-004 run with real PostgreSQL Testcontainers/Docker access; reviewer-owned checklist markers remain under human control.

- [ ] T059 Write failing observability/security tests in `src/test/java/com/telecom/som/shared/ObservabilityIT.java` for safe log fields, correlation propagation, metric label cardinality, health, and protected Actuator/Swagger surfaces (FR-013–FR-014, FR-020; SC-005; depends on T022–T023).
- [ ] T060 [P] Configure UTC structured JSON logging and redaction in `src/main/java/com/telecom/som/shared/SafeRequestLogging.java`; exclude JWTs, credentials, customer/service/idempotency references, and full payloads (FR-014, FR-020; SC-005; CHK029 follow-up; depends on T059).
- [ ] T061 [P] Add low-cardinality submission outcome, error, retrieval/search latency, and database health metrics in `src/main/java/com/telecom/som/shared/ServiceOrderMetrics.java`; keep local metrics role-protected and docs loopback-only through the existing `src/main/resources/application.yml` policy (FR-013–FR-014; SC-004–SC-005; CHK027/CHK030 follow-up; depends on T059).
- [ ] T062 Validate served `/v3/api-docs` against `specs/001-service-order-management/contracts/service-orders.openapi.yaml` in `src/test/java/com/telecom/som/serviceorder/api/OpenApiConformanceTest.java`; assert all request/response/error schemas, ASCII trim, explicit-null rejection, invalid correlation replacement, 512-character input boundaries, and safe Bearer challenge on every 401 (FR-001–FR-003, FR-008–FR-013, FR-015–FR-020; SC-001, SC-003, SC-005–SC-006; C2/D3; depends on T044, T050, T058, T022).
- [ ] T063 Add architecture tests in `src/test/java/com/telecom/som/architecture/ModuleBoundaryTest.java` for domain framework independence, API-to-application dependency, adapter-to-port direction, and constructor injection (FR-001–FR-020; US1–US3; depends on T044, T050, T058).
- [ ] T064 Add PostgreSQL full-flow integration test in `src/test/java/com/telecom/som/serviceorder/ServiceOrderFlowIT.java` covering POST, cross-user retry, detail, search, role boundaries, UTC timestamps, Flyway schema, and real HTTP transport-size rejection separately from application-level 512/513 validation (FR-001–FR-019; SC-001–SC-003, SC-005–SC-006; D3; depends on T044, T050, T058).
- [ ] T065 Create synthetic workload and measurement harness in `src/test/java/com/telecom/som/performance/OrderReadPerformanceIT.java` for 1,000 orders, five simultaneous users, 50 warm-ups per operation, 200 retrievals and 200 searches, approved filter mix, and per-operation/combined p95 (FR-008, FR-010–FR-012; SC-004; CHK034 follow-up; depends on T058).
- [ ] T066 Run SC-004 and record hardware, pinned image tags, dataset, request mix, samples, p95, and any blocker in `specs/001-service-order-management/quickstart.md`; at least 95% of retrieval/search requests must complete within two seconds (FR-008, FR-010–FR-012; SC-004; depends on T065).
- [ ] T067 Update `README.md` and `specs/001-service-order-management/quickstart.md` with environment setup, repeatable Keycloak role checks, Docker Compose startup/shutdown, `mvnw.cmd verify`, synthetic requests, local-only ports, and volume preservation (FR-001–FR-020; SC-001–SC-006; CHK012/CHK036/CHK037 follow-up; depends on T030, T059, T062–T066).
- [ ] T068 Document failed Flyway startup diagnosis, backup/preservation, reviewed forward migration or restore, and no automatic `clean`/`repair` in `README.md` (FR-004–FR-005; CHK016 follow-up; depends on T015, T067).
- [ ] T069 Add `.github/workflows/ci.yml` using Java 21 and the Maven Wrapper to run unit, API contract, architecture, security, and PostgreSQL Testcontainers integration/concurrency suites; fail when Docker is unavailable or a required suite is skipped (FR-001–FR-020; SC-001–SC-006; C1; depends on T008, T059, T062–T065).
- [ ] T070 Run full wrapper `verify`, CI workflow, and Compose readiness checks; record unit, PostgreSQL, API contract, auth, concurrency, and performance evidence plus any sandbox access blocker in `specs/001-service-order-management/quickstart.md` (FR-001–FR-020; SC-001–SC-006; depends on T059, T062–T068, T069).
- [ ] T071 Present implementation evidence against each item of `specs/001-service-order-management/checklists/enterprise.md` using `specs/001-service-order-management/checklists/enterprise-review.md`; this is a release follow-up distinct from the pre-implementation requirements-quality gate, and only the human reviewer changes checklist markers (FR-001–FR-020; SC-001–SC-006; CHK001–CHK040 follow-up; depends on T070).

## Dependencies and delivery order

`T001` is the human pre-implementation requirements-quality gate. After it is addressed, the
conservative sequence is setup `T002–T009`, foundation `T010–T030`, US1 `T031–T044`, US2
`T045–T050`, US3 `T051–T058` with `T072` before `T055`, and cross-cutting `T059–T071`. The foundation blocks all
stories. US2 and US3 can start after their structural repository/security prerequisites and
test fixtures using directly seeded synthetic orders; they do not require the US1 POST endpoint.
Their final full-flow checks depend on completed US1. CI and release evidence follow the
applicable suites. T071 is an implementation-evidence follow-up, separate from T001.

Safe parallel work after stated prerequisites: T005/T006/T007; T011/T014/T018/T019;
US1 test tasks T031–T035; US2 tests T045/T046; US3 tests T051–T053; and cross-cutting
T060/T061 after T059. A `[P]` task shares no unfinished target file with another listed
parallel task. Tasks touching `pom.xml`, `application.yml`, `JwtSecurityConfig.java`,
`ServiceOrderController.java`, `README.md`, or the Flyway migration are sequential at their
phase boundary.

## Implementation strategy and manual infrastructure commands

MVP is the completed human gate, Phase 1, Phase 2, and US1 (Phase 3), followed by applicable
Phase 6 security/contract checks. Add US2 and US3 as independently testable read increments.
Finish all Phase 6 checks, including Java 21 Maven CI, before release review. Each story's tests
seed synthetic data and can run without another story's HTTP endpoint.

If Docker or Maven is inaccessible in the Codex sandbox, a developer with the verified Windows host setup runs the following in PowerShell after implementation, with an untracked `.env.local` containing required values. Record unavailable checks as blocked; do not bypass sandbox restrictions or claim a pass.

```powershell
docker version
docker compose version
docker compose --env-file .env.local -f compose.local.yaml config --quiet
docker compose --env-file .env.local -f compose.local.yaml up -d --wait
.\mvnw.cmd verify
docker compose --env-file .env.local -f compose.local.yaml down
```

No application source, Compose file, containers, or reviewer checklist markers are created or changed by this task-generation step.
