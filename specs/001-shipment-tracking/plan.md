# Implementation Plan: Shipment Tracking

**Spec:** [spec.md](spec.md)  
**Status:** Draft

## Approach

Implement shipment management and tracking as logically separate modules behind a versioned API. Keep them within a modular application boundary initially; do not introduce independent services or a message broker until requirements justify the operational cost.

Persist shipment records and tracking events durably. Enforce source-scoped idempotency at the write boundary, preserving the original event occurrence time and recording server receipt time. Derive or update the shipment's current state only through explicit domain transition rules. Keep planned stops separate from the event timeline.

Technology selection is intentionally deferred. Select the runtime, persistence technology, identity provider, and deployment target after scale, team, integration, and operational constraints are confirmed.

## Affected components

- **API:** Contract validation, authentication/authorization integration, response and error formats.
- **Shipment management:** Shipment creation, references, planned stops, and lifecycle rules.
- **Tracking ingestion:** Source identity, event validation, deduplication, and immutable provenance.
- **Visibility:** Shipment detail and chronologically ordered event retrieval.
- **Audit:** Attributed records for manual or administrative changes.

## Data and API changes

The proposed resources and schemas are defined in [contracts/openapi.yaml](contracts/openapi.yaml); the conceptual model and unresolved decisions are in [data-model.md](data-model.md).

Core records: shipment, shipment reference, planned stop, tracking event, source identity, and audit entry. The tracking idempotency key is scoped to the authenticated source and its `sourceEventId`. Persist UTC instants for event occurrence and receipt. Preserve supplied local timezone context for planned stop times where needed.

## Security and privacy

- Require authentication and authorization for every operation.
- Enforce shipment access using the agreed organization and role model; do not rely on opaque identifiers as authorization.
- Authenticate integration sources separately from human users where appropriate.
- Validate and bound request payloads; avoid logging credentials or unnecessary personal data.
- Confirm data classification, retention, and audit policy before production use.

## Failure handling and operations

- Return machine-readable errors for invalid input, unauthorized access, missing resources, conflicts, and unexpected failures.
- A retry with an identical source/event key and payload returns the existing event; a conflicting payload for the same key is rejected as a conflict.
- Unknown shipment references are rejected; events are never silently attached to another shipment.
- Emit structured logs and metrics for accepted/rejected events, duplicates, processing failures, and request correlation. Do not log secrets or unrestricted payloads.
- Define alert thresholds, service-level objectives, and recovery procedures after stakeholder targets are agreed.

## Verification

- Unit tests for shipment lifecycle transitions, time handling, and event-to-status rules.
- API tests for required fields, authorization, not-found behavior, pagination, and response schemas.
- Integration tests for source-scoped idempotency, exact retries, conflicting retries, late/out-of-order events, and persistence failure behavior.
- Validate the published OpenAPI document and ensure implementation responses match it.
- Test that event receipt and occurrence times remain distinct and that no duplicate event is created on retry.

## Rollout and rollback

- Release behind deployment configuration/feature gating if the selected platform supports it.
- Apply additive schema changes before enabling writes; verify backups and recovery procedures.
- Start with a test integration source and a limited operational cohort; expand after reconciliation and duplicate-delivery checks.
- Define rollback/forward-fix behavior and data migration strategy after selecting storage technology. Never roll back by silently deleting accepted tracking history.

## Risks and open decisions

- Tenant and role boundaries are not yet specified and block production authorization design.
- Carrier integration identity and source-event uniqueness guarantees vary and need partner validation.
- Status transition behavior, cancellation semantics, and exception workflows require product agreement.
- Scale, latency, availability, retention, and residency targets are unknown.
- Technology choices must be recorded in an implementation-specific ADR after the above constraints are understood.
