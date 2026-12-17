# Tasks: Shipment Tracking

**Plan:** [plan.md](plan.md)  
**Status:** Proposed; implementation technology not selected.

## Product and contract decisions

- [ ] Confirm MVP shipment modes, user roles, organization/tenant boundaries, and data access rules.
- [ ] Confirm shipment lifecycle statuses, valid transitions, exception semantics, and late-event behavior.
- [ ] Validate integration source identity, source event ID, authentication, and retry guarantees with initial partners.
- [ ] Agree availability, performance, recovery, retention, data residency, and privacy requirements.
- [ ] Review and version the OpenAPI contract with API consumers.

## Domain and persistence

- [ ] Define shipment, reference, planned stop, event, source, and audit domain types.
- [ ] Implement shipment creation and stable platform identifier generation.
- [ ] Implement planned stop management without mutating observed event history.
- [ ] Implement shipment status transitions as explicit, unit-tested domain rules.
- [ ] Design durable persistence and additive migration strategy after technology selection.
- [ ] Implement source-scoped event deduplication and conflicting-retry behavior.

## API and access

- [ ] Implement shipment create, search, and detail endpoints to the approved OpenAPI contract.
- [ ] Implement planned-stop create/update endpoints with audit records.
- [ ] Implement tracking event ingestion and paginated event retrieval.
- [ ] Implement exception listing and auditable resolution.
- [ ] Enforce user and integration authorization according to the agreed access model.
- [ ] Return documented validation, authorization, conflict, not-found, and retryable error responses.
- [ ] Validate and bound request sizes and user-supplied values.

## Web application

- [ ] Implement the shipment list with identifier/reference search, status filtering, and pagination.
- [ ] Implement shipment creation and detail views with planned stops, observed-event timeline, and exceptions clearly separated.
- [ ] Implement planned-stop editing and exception resolution using server-confirmed results.
- [ ] Add accessible loading, empty, validation, authorization, conflict, and service-error states.
- [ ] Integrate the approved identity/session strategy without storing long-lived credentials in browser local storage.

## Verification and operations

- [ ] Add tests for lifecycle transitions, timestamp handling, and event provenance.
- [ ] Add API tests for validation, access boundaries, pagination, and not-found behavior.
- [ ] Add integration tests for exact duplicate retries, conflicting retries, late/out-of-order events, and persistence failures.
- [ ] Validate generated API documentation against the OpenAPI contract.
- [ ] Add structured logs, metrics, and correlation IDs without logging secrets or unnecessary personal data.
- [ ] Document deployment, backup/restore, alerting, and integration recovery procedures for the selected platform.
- [ ] Pilot with a test source and reconcile accepted events before enabling production traffic.
