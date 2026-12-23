# Data Model: Initial Service Order Management

**Source**: [approved specification](./spec.md)  
**Contract**: [service-orders.openapi.yaml](./contracts/service-orders.openapi.yaml)

## Service Order aggregate

Canonical entity name for task traceability: `ServiceOrder`. Its field names below are the
canonical persistence names used by implementation tasks.

| Field | PostgreSQL representation | Rule / purpose |
|---|---|---|
| `id` | `uuid` primary key | Internal identity, generated on creation; never exposed as the order reference. |
| `order_reference` | `varchar(64)` unique, not null | Public immutable `SO-` plus UUID v4 hex; URL-safe and case-sensitive. |
| `idempotency_reference` | `varchar(128)` unique, not null | Module-wide immutable submission identity, independent of operator. |
| `customer_reference` | `varchar(64)` not null | Trimmed external customer identifier; existence is not checked here. |
| `service_type` | `varchar(16)` not null | `BROADBAND` or `MOBILE`. |
| `order_type` | `varchar(16)` not null | `ACTIVATION` or `CANCELLATION`. |
| `service_reference` | `varchar(64)` null | Required for cancellation; null for activation. Identifies the intended existing service without verifying existence. |
| `status` | `varchar(16)` not null | `SUBMITTED` for every order in this feature. |
| `created_at` | `timestamptz` not null | System-generated creation instant; immutable. |
| `updated_at` | `timestamptz` not null | Same instant as `created_at` on creation; only a future actual mutation can advance it. |

No separate persistent Submission Reference table is needed: the unique
`idempotency_reference` on the Service Order is the binding. The canonical payload for retry
comparison consists of trimmed, case-sensitive `customer_reference`, `service_type`, `order_type`,
and `service_reference` for cancellation. The idempotency reference stays bound for the lifetime
of the order record. User identity and roles are supplied by the identity provider, not stored
in this aggregate. Cross-user retries are allowed for authorized Order Operators.

## Invariants and state

- Only surrounding ASCII spaces (`U+0020`) and horizontal tabs (`U+0009`) are removed from
  supplied references before validation, comparison, or storage. Internal whitespace and all
  other control characters are invalid. Customer, service, and idempotency references permit
  ASCII letters, digits, hyphen, underscore, period, and slash. Customer and service references
  have 1–64 characters; idempotency references have 1–128. Public order references have 1–64
  letters, digits, hyphen, underscore, or period, excluding slash so they fit one URL segment.
- Each application-visible supplied reference is checked for an untrimmed maximum of 512
  characters before normalization. This boundary input limit does not change the stored
  `varchar(64)`/`varchar(128)` constraints or the canonical comparison fields. HTTP transport
  request-size safeguards are separate from this application validation rule.
- `ACTIVATION` requires `service_reference IS NULL`; `CANCELLATION` requires a nonblank
  `service_reference`. The API distinguishes omitted/null from a supplied value and rejects a
  supplied service reference on activation, including explicit JSON null.
- Each order begins in `SUBMITTED`. There are no modification operations or lifecycle transitions
  in this feature. Service cancellation is an order type, not a transition of this record.
- Both timestamps represent a single UTC instant on insert. Reads and idempotent retries do not
  update them. API serialization uses ISO 8601 with `Z` for UTC.
- Database check constraints enforce enum values, conditional service reference presence, and
  `updated_at >= created_at`. Input validation provides field-level errors before persistence;
  database constraints remain the final integrity boundary.

## Migration design

`V1__create_service_orders.sql` is the initial versioned Flyway migration. It creates the table,
primary key, unique constraints, check constraints, and search indexes. Hibernate's `ddl-auto`
is `validate` in every runtime profile. Flyway owns all future schema changes. Before executing
the migration, review data preservation and a forward recovery path; no production data exists
for V1. An incompatible future migration requires staged deployment and a separate migration
plan.
Name the public-reference unique constraint `uq_service_orders_order_reference` and the
idempotency unique constraint `uq_service_orders_idempotency_reference` so collision handling can
classify the intended SQLSTATE 23505 and constraint without conflating other integrity failures.

Local Compose uses a dedicated application PostgreSQL 18.7 database with a named volume at
`/var/lib/postgresql`; Keycloak has a separate PostgreSQL 18.7 database and volume. Flyway
connects only to the application database. Testcontainers creates an isolated PostgreSQL 18.7
database for integration tests and does not attach either Compose volume.

**Migration failure rule**: A failed Flyway migration stops application startup; Hibernate
validation does not proceed. Never run automatic `clean`, `baseline`, or `repair` to conceal a
failure. The implementation owner records the failed version and database state, preserves a
backup or disposable local volume snapshot as appropriate, and proposes a reviewed forward
migration. If forward recovery cannot preserve data, restore the last known-good backup and
restart the previous application version. The project owner approves any data-destructive
recovery before it is performed. Rehearse V1 startup and failure handling against an isolated
database before release.

Indexes:

1. Unique btree on `order_reference` for direct lookup and exact search.
2. Unique btree on `idempotency_reference` for atomic concurrent submission arbitration.
3. Btree on `(created_at DESC, order_reference DESC)` for default listing and stable ordering.
4. Btree on `(customer_reference, created_at DESC, order_reference DESC)` for customer search.
5. Btree on `(service_type, status, created_at DESC, order_reference DESC)` for the supported
   combined service/status filter. The planner may still choose another index for selective
   combinations; verify against the 1,000-order target before adding indexes.

The API's `totalElements` is the count matching the same filters at query time. A separate page
request may see new orders and a different count. Sorting by immutable creation time and unique
order reference guarantees a total order for an unchanged set.
Within one page response, the item query and count query share a read-only REPEATABLE READ
transaction snapshot, so `items` and `totalElements` describe the same matching set. Each new
page request starts a new snapshot; this does not promise cross-request stability after inserts.

## Transaction and concurrency sequence

1. Authenticate and authorize the caller; parse and normalize request fields.
2. Validate all domain rules, including activation/cancellation service reference rules.
3. Generate UUID and public order reference; capture one UTC instant for both timestamps.
4. Through an explicit application transaction-coordination port backed by infrastructure,
   open one READ COMMITTED write transaction for one insert attempt using
   `ON CONFLICT (idempotency_reference) DO NOTHING RETURNING id`. Do not first query the
   reference to decide whether to insert.
5. If inserted, commit and return 201 with the new order. If not inserted, issue a distinct read
   statement after the unique conflict has settled. Compare canonical fields. Return 200 with
   the original order if identical; return 409 without mutation if different.
6. If SQLSTATE 23505 names only `uq_service_orders_order_reference`, roll back and fully end
   that attempt's transaction before generating a new public reference and beginning the next
   READ COMMITTED transaction, at most three insert attempts total. Other constraint errors are
   not retryable public-reference collisions. Do not turn such a collision into an idempotency
   conflict. If all three attempts collide, return a
   transient 503 problem and create no order or idempotency binding; the caller may retry with
   the same idempotency key. This is the project-owner-approved CHK020 outcome.

The unique constraint serializes contenders for one idempotency reference. A losing insert waits
for the winner's commit or rollback. Under READ COMMITTED, the subsequent statement can observe
the committed row. A rollback allows another contender to insert. Concurrent integration tests
must verify identical and conflicting requests, including requests from different Operators.
The transaction coordinator must execute a distinct post-conflict read statement with a fresh
READ COMMITTED snapshot after the losing insert has settled, without relying on self-invoked
transaction annotations. Tests must also prove rollback completion before the next collision
attempt and no order/key persistence after all three attempts fail.

## Requirement traceability

| Requirement | Design and contract location | Acceptance evidence |
|---|---|---|
| FR-001 | Plan §Contract first; OpenAPI POST and `Idempotency-Key` | User Story 1 scenarios 1–2 |
| FR-002 | `service_type`, `order_type` checks; request schemas | User Story 1 scenarios 1–2; SC-001 |
| FR-003 | Domain validation; OpenAPI 400 Problem | User Story 1 scenarios 5, 8–10; SC-003 |
| FR-004 | Unique `order_reference`, status check; response schema | User Story 1 scenarios 1–2; SC-001 |
| FR-005 | `timestamptz`, same-instant insert; UTC response fields | User Story 1 scenarios 1 and 3 |
| FR-006 | Unique `idempotency_reference`, canonical comparison; POST 200 | User Story 1 scenario 3; SC-002 |
| FR-007 | Atomic insert/conflict read; POST 409 | User Story 1 scenario 4; SC-002 |
| FR-008 | JPA lookup; GET detail response | User Story 2 scenario 1 |
| FR-009 | GET 404 Problem | User Story 2 scenario 2 |
| FR-010 | Read snapshot, ordering indexes, page schema | User Story 3 scenarios 1, 3, 6; SC-006 |
| FR-011 | Exact AND filter predicates and query parameters | User Story 3 scenarios 2–3; SC-006 |
| FR-012 | 1-based page and size parameters | User Story 3 scenario 1; Edge Cases |
| FR-013 | JWT role mapping, filter-chain entry point/denied handler, safe Bearer challenge | User Stories 1–3 authorization scenarios; SC-005 |
| FR-014 | Safe Problem details, logs, synthetic fixtures | Edge Cases; SC-005; review of all example data |
| FR-015 | Conditional `service_reference` check; request variants | User Story 1 scenarios 2, 7–9 |
| FR-016 | 512-character raw boundary, normalization and canonical field constraints; input schemas | User Story 1 scenarios 10, 14–16; SC-003 |
| FR-017 | Cancellation response variant; page item schema | User Story 2 scenario 1; User Story 3 scenario 2 |
| FR-018 | Strict request DTOs, 400 Problem with unknown-field violation | User Story 1 scenario 12; SC-003 |
| FR-019 | Three-attempt collision bound, rollback, 503 Problem | User Story 1 scenario 13; no-persistence assertion |
| FR-020 | Replace invalid or absent caller correlation ID; return effective safe value | Cross-cutting correlation-ID acceptance scenarios 1–3; security-filter and API tests |
