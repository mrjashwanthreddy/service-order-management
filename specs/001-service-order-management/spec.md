# Feature Specification: Initial Service Order Management

**Feature Branch**: `feature-001` (existing branch; no branch hook ran)

**Created**: 2026-12-23

**Status**: Approved by project owner on 2026-12-23 for implementation planning; architecture and API design approved with final refinements on 2026-12-23

**Approval**: Project owner approved the clarified specification, the two role/order refinements,
and the architecture/API design with five final refinements on 2026-12-23. Implementation
verification, reviewer checklist assessment, and production release remain separate gates.

**Input**: Authorized telecom operations users submit, retrieve, list, and search broadband and mobile activation and cancellation service orders, with validation, idempotency, timestamps, and role-based access.

## Clarifications

### Session 2026-12-23

- Q: If two authorized Order Operators submit the same idempotency reference, should they share one order even when they are different users? → A: The reference is module-wide; identical details return the original order across users, while different details are rejected.
- Q: For a cancellation order, must this module verify that the referenced service actually exists before accepting the order? → A: Require a present, well-formed service reference; do not verify service existence in this feature.
- Q: What characters and maximum lengths should customer, service, and idempotency references accept? → A: Letters, digits, hyphen, underscore, period, and slash; customer and service references are at most 64 characters, and idempotency references at most 128.
- Q: What order volume and response-time target should this learning project use for order retrieval and search? → A: With 1,000 synthetic orders and 5 simultaneous users, at least 95% of retrievals and searches complete within 2 seconds.
- Q: If an activation order includes an existing service reference even though activation does not require one, should the order be accepted? → A: Reject activation orders that include a service reference.

### Project Owner Approval 2026-12-23

- Cancellation order details, including retrieval and search results, include the service
  reference that identifies the service requested for cancellation.
- A user with both Order Viewer and Order Operator roles has Order Operator privileges.

### Project Owner API Decision Approval 2026-12-23

- **CHK006**: Unknown JSON properties in order submissions are rejected with HTTP 400 and the
  same structured validation error response used for other invalid requests.
- **CHK007**: Every supplied reference is trimmed before its character and length rules are
  evaluated. OpenAPI input schemas describe the normalized constraints without rejecting
  otherwise valid surrounding whitespace.
- **CHK020**: After the bounded attempts to generate a unique public order reference are
  exhausted, submission returns HTTP 503. No partial order or idempotency binding is persisted;
  retrying with the same idempotency reference remains safe.

These approvals apply to the named decisions. The broader architecture and API approval is
recorded below; implementation and release review gates in constitution 1.0.0 remain in force.

### Project Owner Architecture and API Approval 2026-12-23

The project owner approved the proposed modular monolith, persistence, local infrastructure,
security, and `/api/v1` API design subject to these final refinements, now reflected in the
specification and contract:

- Trim only surrounding ASCII space (`U+0020`) and horizontal tab (`U+0009`) from supplied
  references; reject every other control character, including carriage return and line feed.
- ACTIVATION requests omit `serviceReference`; explicit JSON `null` is rejected.
- An invalid optional `X-Correlation-ID` request value is replaced with a generated safe value
  when it reaches the application, rather than causing a validation error.
- HTTP 401 responses include `WWW-Authenticate: Bearer`.
- Generated public order references use URL path-safe letters, digits, period, underscore, and
  hyphen. External customer, service, and idempotency references may also contain slash.

No blocking design issue remains for task generation. Reviewer-owned checklist assessment and
production release approval remain separate constitution gates.

### Project Owner Analysis Remediation Approval 2026-12-23

The project owner approved remediation of analysis findings C1, S1–S4, G1, C2, T1–T2,
D1–D3. Each application-visible, untrimmed customer, service, idempotency, or supplied public
order reference is limited to 512 characters before the existing ASCII space/tab normalization
and canonical length checks. Values above 512 are invalid. This is the only change to approved
business acceptance rules. Bearer challenges may include safe standards-compliant parameters;
they must never disclose a token, credentials, customer data, or order details. Requirements
quality review remains human-owned and must be addressed before implementation, or the owner
must explicitly authorize proceeding despite unchecked review items when prompted.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Submit a service order (Priority: P1)

As an Order Operator, I can submit a valid service order and receive its unique reference and
SUBMITTED status, so the order can be tracked without creating duplicates when I retry.

**Why this priority**: Submission establishes the order record and its reference; the other
journeys depend on orders existing.

**Independent Test**: Using synthetic customer references, submit each supported service and order
type combination, then retry and vary the same idempotency reference to verify the outcomes.

**Acceptance Scenarios**:

1. **Given** an authenticated Order Operator supplies a customer reference, broadband service,
   activation order type, and unused idempotency reference, **When** the order is submitted,
   **Then** exactly one order is created with a unique order reference, SUBMITTED status, and
   equal creation and modification timestamps representing the same UTC instant.
2. **Given** an authenticated Order Operator supplies mobile service, cancellation order type,
   and a well-formed reference identifying the service to cancel with all mandatory details,
   **When** the order is submitted, **Then** the order is accepted with SUBMITTED status and a
   unique order reference without checking service existence.
3. **Given** an order was accepted, **When** the same or another authorized Order Operator submits
   the same idempotency reference and identical order details, **Then** the original order
   reference and details are returned and no additional order or timestamp change occurs.
4. **Given** an idempotency reference was used for one order, **When** it is reused with different
   order details, **Then** the submission is rejected and the original order remains unchanged.
5. **Given** any mandatory detail is missing or invalid, **When** submission is attempted,
   **Then** the order is rejected with a reason and no order is created.
6. **Given** an authenticated Order Viewer, **When** order submission is attempted, **Then**
   access is denied and no order is created.
7. **Given** an activation submission without an existing service reference, **When** all other
   details are valid, **Then** the order is accepted.
8. **Given** a cancellation submission without an existing service reference, **When** it is
   submitted, **Then** it is rejected and no order is created.
9. **Given** an activation submission containing a service reference, **When** it is submitted,
   including explicit JSON null, **Then** it is rejected and no order is created.
10. **Given** a customer, service, or idempotency reference with an invalid character or above
    its maximum length, **When** an order is submitted, **Then** it is rejected with the field
    identified and no order is created.
11. **Given** an authenticated user with both Order Viewer and Order Operator roles, **When**
    that user submits a valid order, **Then** the order is accepted with Operator privileges.
12. **Given** an otherwise valid submission contains an unknown JSON property, **When** an
    Order Operator submits it, **Then** HTTP 400 identifies the property in the standard
    validation error response without echoing its value and no order is created.
13. **Given** a submission would collide on every permitted generated order reference attempt,
    **When** the bounded attempts are exhausted, **Then** HTTP 503 is returned, no order or
    idempotency binding is persisted, and a retry with the same idempotency reference can succeed.
14. **Given** a reference with permitted surrounding whitespace and a valid trimmed value,
    **When** an Order Operator submits it, **Then** validation and idempotency comparison use the
    trimmed value.
15. **Given** a reference containing carriage return, line feed, or any control character other
    than surrounding horizontal tabs, **When** it is submitted, **Then** it is rejected with
    HTTP 400 and no order is created.
16. **Given** an application-visible reference of at most 512 untrimmed characters, **When**
    submitted, **Then** surrounding ASCII spaces/tabs are removed before canonical validation;
    **and given** more than 512 untrimmed characters, **When** submitted, **Then** HTTP 400 is
    returned and no order is created.

---

### User Story 2 - Retrieve an order (Priority: P2)

As an Order Operator or Order Viewer, I can retrieve an order by its reference to check its
customer reference, service and order types, status, and timestamps.

**Why this priority**: Direct retrieval enables routine order tracking immediately after
submission.

**Independent Test**: Given one pre-existing synthetic order, retrieve it as each authorized
role and attempt retrieval with a missing reference and an unauthenticated identity.

**Acceptance Scenarios**:

1. **Given** an existing order, **When** an authenticated Order Operator or Order Viewer requests
   its reference, **Then** the matching order details, SUBMITTED status, and timestamps are shown;
   cancellation details include the service reference.
2. **Given** no order has the requested reference, **When** an authorized user requests it,
   **Then** a not-found outcome is shown without another order's details.
3. **Given** an unauthenticated user, **When** that user requests order details, **Then** access
   is denied with HTTP 401 and `WWW-Authenticate: Bearer`, and no order data is disclosed.
4. **Given** an authenticated user with neither Order Operator nor Order Viewer role, **When**
   that user requests order details, **Then** access is denied and no order data is disclosed.

---

### User Story 3 - List and search orders (Priority: P3)

As an Order Operator or Order Viewer, I can browse orders in pages and search by order reference,
customer reference, service type, and status to locate work I need to track.

**Why this priority**: Search improves efficiency once multiple orders exist, while direct
retrieval already covers immediate tracking.

**Independent Test**: Given a synthetic set spanning both service types and multiple customer
references, verify pages, combined filters, empty results, and access for both roles.

**Acceptance Scenarios**:

1. **Given** more orders than fit on one page, **When** an authorized user lists orders,
   **Then** a page of results and the total matching count are shown. If the matching set is
   unchanged between requests, adjacent pages contain no repeated or omitted orders.
2. **Given** orders with different references, customers, and service types, **When** an
   authorized user searches using one or more supported filters, **Then** only orders matching
   every supplied filter are shown.
3. **Given** no orders match a search, **When** an authorized user searches, **Then** an empty
   result with a zero matching count is shown.
4. **Given** an unauthenticated user, **When** that user lists or searches orders, **Then**
   access is denied and no order data is disclosed.
5. **Given** an authenticated user with neither permitted role, **When** that user lists or
   searches orders, **Then** access is denied and no order data is disclosed.
6. **Given** a new matching order is created between page requests, **When** the user requests
   the next page, **Then** the page reflects the current matching set; an order previously seen
   may reappear or an older order may shift to a later page.

### Cross-cutting Correlation-ID Acceptance (FR-020)

1. **Given** a valid 1–64-character caller `X-Correlation-ID`, **When** an authorized request
   succeeds, **Then** the same safe ID is returned in the response header and Problem body if
   an application error occurs.
2. **Given** an absent or invalid caller `X-Correlation-ID` that reaches the application,
   **When** an authorized request succeeds or fails, **Then** a generated safe ID appears in the
   response header and any Problem body; the invalid input is never echoed or logged.
3. **Given** a request is rejected by the Spring Security filter chain with HTTP 401 or 403,
   **When** its correlation ID is valid, invalid, or absent, **Then** the effective safe ID is
   present in the response header and Problem body; every 401 includes a Bearer challenge with
   no sensitive authentication information.

---

### Edge Cases

- Blank or whitespace-only customer and idempotency references are invalid.
- References containing spaces, control characters, or characters outside letters, digits,
  hyphen, underscore, period, and slash are invalid after surrounding ASCII spaces and horizontal
  tabs are removed. Carriage return, line feed, and all other control characters are invalid.
- Customer and service references over 64 characters, and idempotency references over 128
  characters, are invalid after surrounding whitespace is removed.
- Any application-visible supplied reference over 512 untrimmed characters is invalid before
  normalization; transport-level request-size limits are separate safeguards.
- A cancellation without an existing service reference is invalid. An activation does not
  accept one.
- An unsupported service type, order type, or status filter is rejected with a clear reason.
- Two simultaneous submissions with the same idempotency reference and identical details result
  in one order; submissions with different details yield one accepted order and one rejection.
- A retry after an uncertain submission outcome returns the accepted order if the original
  submission succeeded.
- Unknown JSON properties are rejected with HTTP 400 and a field-specific standard error;
  authentication and role checks still apply before order data is processed.
- Exhausting the bounded public-reference generation attempts returns HTTP 503 with no partial
  order or idempotency binding; the same key remains safe to retry.
- A request for an unknown order reference returns not found, without revealing other orders.
- An empty order collection yields an empty page and a zero matching count.
- Invalid page number or page size is rejected; requesting a page beyond the last page yields
  an empty page with the unchanged total matching count.
- New orders between page requests can shift page boundaries and change the total count; no
  cross-request snapshot is promised.
- Missing authentication and an authenticated identity without either permitted role are denied.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST allow an authenticated Order Operator to submit an order with a
  customer reference, service type, order type, and idempotency reference.
- **FR-002**: The system MUST accept BROADBAND and MOBILE as service types and ACTIVATION and
  CANCELLATION as order types, including all four combinations.
- **FR-003**: The system MUST reject missing, blank, or unsupported mandatory order details and
  provide a reason without creating an order.
- **FR-004**: Each accepted new order MUST receive a unique, stable service order reference and
  initial status SUBMITTED. The generated order reference MUST be 1 to 64 characters and contain
  only URL path-safe letters, digits, hyphen, underscore, or period.
- **FR-005**: Each order MUST record a creation timestamp and modification timestamp; both MUST
  be generated by the system as UTC instants and represent the same creation event when the order
  is accepted. Creation time MUST remain immutable; modification time MUST change only when the
  order is actually changed by a future supported capability. Retries and reads MUST NOT change
  either timestamp.
- **FR-006**: An idempotency reference MUST be unique across the module. Repeating it with
  identical order details, including from another authorized Order Operator, MUST return the
  original order and MUST NOT create or modify an order.
- **FR-007**: Reusing an idempotency reference with different order details MUST be rejected,
  including when concurrent submissions race; the accepted order MUST remain unchanged.
- **FR-008**: An authenticated Order Operator or Order Viewer MUST be able to retrieve an
  individual order by its order reference and see its customer reference, service type, order
  type, status, creation timestamp, and modification timestamp. Cancellation order details MUST
  include the service reference.
- **FR-009**: Retrieval of an unknown order reference MUST yield a not-found outcome without
  disclosing other orders.
- **FR-010**: An authenticated Order Operator or Order Viewer MUST be able to list orders in
  newest-first pages with a total matching count. For an unchanged matching set, repeated page
  requests MUST return the same order and adjacent pages MUST contain no duplicates or omissions.
  When new matching orders arrive between requests, results and counts MUST reflect the current
  set; cross-request snapshot consistency is not required.
- **FR-011**: An authenticated Order Operator or Order Viewer MUST be able to filter listed orders
  by exact order reference, exact customer reference, service type, and order status; multiple
  supplied filters MUST all apply.
- **FR-012**: Listing and searching MUST support page numbers starting at 1 and page sizes from
  1 through 100; omitted values MUST default to page 1 and size 20.
- **FR-013**: Unauthenticated users MUST be denied all order operations. Order Viewers MUST be
  denied submission. Only Order Operators and Order Viewers MUST be allowed to view, list, or
  search orders. A user with both roles MUST have Order Operator privileges. Identities without
  either permitted role MUST be denied all operations. Every HTTP 401 response MUST include
  a `WWW-Authenticate` Bearer challenge; safe standards-compliant challenge parameters MAY be
  included, but credentials, tokens, customer data, and order details MUST NOT be disclosed.
- **FR-014**: The system MUST use synthetic or irreversibly anonymized data for examples, test
  fixtures, and demonstrations; order details and error messages MUST NOT expose credentials.
- **FR-015**: CANCELLATION orders MUST include a well-formed reference identifying the existing
  service to cancel. The module MUST validate the reference format but MUST NOT require service
  existence verification in this feature. ACTIVATION orders MUST omit the service reference;
  an activation that includes one, including explicit JSON null, MUST be rejected.
- **FR-016**: Customer and service references MUST contain 1 to 64 characters after surrounding
  ASCII spaces and horizontal tabs are removed; idempotency references MUST contain 1 to 128.
  Each MUST contain only ASCII letters, digits, hyphen, underscore, period, or slash after
  trimming. Supplied public order references for retrieval or search MUST contain only ASCII
  letters, digits, hyphen, underscore, or period and be at most 64 characters after trimming.
  Other control characters, including carriage return and line feed, MUST be rejected. Matching
  MUST remain case-sensitive. These rules apply to request bodies, headers, path references,
  and query filters wherever a reference is supplied. Each application-visible untrimmed
  reference MUST be at most 512 characters before normalization; longer values MUST be rejected
  with HTTP 400. Transport-level request-size limits apply separately before application parsing.
- **FR-017**: Every order detail representation, including a listing or search result, MUST
  include the service reference for cancellation orders and omit it for activation orders.
- **FR-018**: An order submission containing any unknown JSON property MUST be rejected with
  HTTP 400 and the standard field-specific validation error response, without creating an order.
- **FR-019**: If bounded attempts to generate a unique public order reference are exhausted,
  submission MUST return HTTP 503 without persisting an order or idempotency binding. A later
  submission with the same idempotency reference MUST remain eligible for normal processing.
- **FR-020**: If an optional correlation ID reaches the application but is absent or invalid,
  the system MUST generate and return a safe correlation ID instead of rejecting the request.

### Key Entities *(include if feature involves data)*

- **Service Order**: A request to activate or cancel a broadband or mobile service for a
  customer reference. It has a unique order reference, service type, order type, SUBMITTED
  status, creation timestamp, and modification timestamp. A cancellation also identifies the
  existing service by its service reference.
- **Submission Reference**: The idempotency reference supplied with an order and its associated
  order details and accepted Service Order. It is unique across the module, independent of the
  submitting operator, and establishes whether a repeated submission is a safe retry or conflict.
- **Operations User**: An authenticated person whose Order Operator or Order Viewer role
  determines permitted order actions. User account management is outside this feature.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In acceptance testing, 100% of valid submissions across all four service and order
  type combinations receive one unique reference and SUBMITTED status.
- **SC-002**: In 100 repeated and concurrent retry trials using synthetic data, identical
  submissions create exactly one order, and conflicting submissions never alter that order.
  The reproducible matrix is 20 same-operator identical, 20 different-payload conflict,
  20 cross-operator identical, 20 concurrent (10 identical and 10 conflicting), and
  20 winner-rollback trials.
- **SC-003**: In acceptance testing with synthetic data, 100% of submissions missing or
  violating a required field or containing an unknown JSON property are rejected with a
  field-specific reason and create no order.
- **SC-004**: With 1,000 synthetic orders and 5 simultaneous operations users, at least 95% of
  order retrieval and search requests complete within 2 seconds.
- **SC-005**: In access acceptance tests, 100% of unauthenticated and unauthorized attempts are
  denied without disclosing order details or creating an order.
- **SC-006**: In acceptance testing with an unchanged matching set, 100% of list and search
  results match supplied filters, report the correct total, and contain no duplicates or
  omissions across adjacent pages.

## Assumptions

- Customer references identify customers for this module; customer verification and account
  management are outside this feature.
- Cancellation references identify a service that the operator intends to cancel. This module
  does not have a service inventory and cannot verify that the service exists or belongs to the
  customer; such verification is deferred to a future capability.
- Order details used to compare idempotent submissions are the customer reference, service type,
  order type, and service reference for cancellations. Only surrounding ASCII spaces and
  horizontal tabs in references are ignored; letter case and internal characters remain
  significant. Reference lengths are evaluated after that normalization. An idempotency reference remains bound to
  its order for the lifetime of that order record.
- Public order references are generated URL path segments and exclude slash. The externally
  supplied customer, service, and idempotency references are not used as path segments and may
  contain slash under FR-016.
- Searching by order reference or customer reference uses exact matching. Multiple filters are
  combined, and results are ordered by creation time descending with order reference as the
  stable tie-breaker. This ordering guarantees stable pages only while the matching set is
  unchanged; it does not freeze results across page requests when new orders arrive.
- This initial module creates orders only in SUBMITTED status. Order editing, cancellation of an
  order record, and later lifecycle transitions are outside this feature; CANCELLATION is the
  type of service request, not a lifecycle transition.
- An existing enterprise identity service supplies authenticated users and role membership.
  Identity administration is outside this feature.
- Actual telecom service provisioning, external CRM and billing integrations, a frontend
  application, and a reporting dashboard are outside this feature.
