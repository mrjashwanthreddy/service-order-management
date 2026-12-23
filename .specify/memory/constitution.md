<!--
Sync Impact Report (remove before committing)
- Version change: unratified template -> 1.0.0 (initial ratification).
- Modified principles: none; the template contained placeholders only.
- Added principles: I. Java Platform and Build; II. Modular Monolith and Clean Architecture;
  III. Persistence and Schema Evolution; IV. API Contracts First; V. Security and Validation;
  VI. Layered Verification; VII. Transactions and Idempotency; VIII. Operational Observability;
  IX. Spec-Driven Delivery and Approval; X. Secret and Test Data Hygiene.
- Added sections: Engineering Constraints; Delivery Workflow.
- Removed sections: none; placeholder sections were resolved.
- Template synchronization: tasks-template.md testing instructions aligned with Principle VI.
- Follow-up TODOs: none.
-->
# Telecom Service Order Management System Constitution

## Core Principles

### I. Java Platform and Build
Production services MUST use Java 21, Spring Boot, and Maven. The Maven build MUST declare the
Java release and manage dependencies reproducibly. A platform or major dependency change requires
an approved constitutional amendment so the supported runtime remains explicit.

### II. Modular Monolith and Clean Architecture
The system MUST be deployed as a modular monolith with explicit module ownership and dependency
boundaries. Domain rules MUST remain independent of HTTP, persistence, and framework adapters;
application use cases MUST coordinate domain behavior through defined interfaces. Cross-module
access MUST use published contracts rather than another module's internal classes or tables.
This preserves a coherent service order model while allowing modules to evolve safely.

### III. Persistence and Schema Evolution
Persistent business data MUST use PostgreSQL with Spring Data JPA. Every schema change MUST be
delivered as a versioned Flyway migration; production schemas MUST NOT rely on automatic JPA DDL
updates. Migrations MUST be reviewed for data preservation, repeatable deployment, and rollback or
forward-recovery strategy. This keeps application and database versions auditable.

### IV. API Contracts First
Every externally exposed API MUST have an OpenAPI contract before implementation. The contract
MUST define request and response schemas, validation errors, authentication requirements, and
compatible change behavior. Implementations and published OpenAPI documentation MUST remain in
sync, with breaking changes reviewed and versioned explicitly. This gives API consumers a stable
integration boundary.

### V. Security and Validation
Every endpoint MUST enforce authentication and authorization appropriate to its operation. All
untrusted input MUST be validated at the boundary, and business invariants MUST also be enforced
in the domain. Error responses and logs MUST avoid exposing secrets or sensitive customer data.
Threats to order integrity, data access, and external integrations MUST be considered during
design and review.

### VI. Layered Verification
Changes to business behavior MUST include unit tests for domain rules, integration tests for
persistence and module interactions, and API contract tests for exposed endpoints. Tests MUST
cover successful behavior, relevant failures, and authorization or validation boundaries. CI
MUST run the applicable test suites before a change is approved. These layers catch different
classes of regressions in service order processing.

### VII. Transactions and Idempotency
Use cases that change order state MUST define a transaction boundary and document which writes
are atomic. Retried commands and externally triggered operations MUST have an idempotency strategy
that prevents duplicate orders, state transitions, and downstream effects. Concurrency and
failure behavior MUST be verified with tests. This protects order integrity under retries and
partial failures.

### VIII. Operational Observability
The service MUST emit structured logs, propagate a correlation ID through request handling and
outbound calls, and expose metrics for order volume, failures, latency, and integration health.
Logs and metrics MUST support tracing an order operation without revealing sensitive data.
Operational signals MUST be defined for new workflows before release so failures can be found
and diagnosed.

### IX. Spec-Driven Delivery and Approval
Each feature MUST begin with a reviewed specification of behavior and acceptance criteria before
planning or implementation. Plans and tasks MUST document constitution compliance and the
required verification. Human approval MUST gate the feature specification, architecture or API
contract decisions that affect consumers, and release of production changes. Approval decisions
and exceptions MUST be recorded in the relevant feature artifacts.

### X. Secret and Test Data Hygiene
Credentials, tokens, keys, and connection secrets MUST NOT be hardcoded in source, configuration,
templates, tests, or documentation. Sensitive customer or production data MUST NOT be used as
test fixtures. Secrets MUST come from an approved runtime secret source, and tests MUST use
synthetic or irreversibly anonymized data. This limits credential exposure and privacy risk.

## Engineering Constraints

Module boundaries, order state transitions, and external API contracts MUST be documented in
feature plans. Persistence mappings MUST not replace domain invariants. New integrations MUST
specify timeout, retry, idempotency, and failure handling. Performance and retention targets MUST
be stated in feature specifications when they affect acceptance or operations.

## Delivery Workflow

The delivery sequence MUST be specification, human review, implementation plan, tasks,
implementation, verification, and release approval. A plan MUST check every applicable principle
before design work and again after design. Tasks MUST include migration, security, observability,
and required test work where relevant. Reviewers MUST reject changes with unresolved constitution
violations unless an approved, documented exception includes a reason and remediation plan.

## Governance

This constitution governs all project work and takes precedence over conflicting local practices
and generated templates. Amendments MUST be proposed with a rationale and impact assessment,
reviewed by the designated human project owner, and approved before taking effect. An amendment
MUST update the version and amendment date and identify any affected feature artifacts or
templates. Versioning follows semantic versioning: MAJOR for incompatible governance changes or
removed or redefined principles, MINOR for added principles or materially expanded guidance, and
PATCH for non-semantic clarifications. Every specification, plan, and change review MUST check
applicable principles; documented exceptions require human approval and a remediation plan.

**Version**: 1.0.0 | **Ratified**: 2026-12-23 | **Last Amended**: 2026-12-23
