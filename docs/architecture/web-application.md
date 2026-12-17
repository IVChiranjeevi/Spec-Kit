# Web Application Model

**Status:** Proposed user-interface model  
**Scope:** Operations workflows for shipment tracking  
**Last updated:** 2026-12-17

## Purpose and boundary

The browser-based web application is the primary interface for operations and customer-service users. It presents shipment data and submits user commands through the versioned API. It does not access the database, carrier systems, or internal domain modules directly.

This document defines information architecture and interaction behavior, not a visual design system, framework, or deployment topology.

## Primary screens

| Screen | Main content and actions | API interaction |
|---|---|---|
| Shipment list | Search by shipment ID or business reference; filter by status; browse paginated results; open a shipment. | `GET /shipments` |
| Create shipment | Enter one or more references and an ordered origin/destination plan; validate required fields and times before submit. | `POST /shipments` |
| Shipment detail | View current status, references, planned stops, tracking timeline, and exceptions. | `GET /shipments/{shipmentId}`, planned-stop and tracking-event reads, exception read. |
| Planned-stop editor | Add or revise a planned stop and its local/offset-aware schedule. | `POST /shipments/{shipmentId}/planned-stops`, `PATCH /shipments/{shipmentId}/planned-stops/{stopId}` |
| Exception review | Inspect source, status, timestamps, and resolution history; resolve an open exception with an explanation when authorized. | `GET /shipments/{shipmentId}/exceptions`, `PATCH /shipments/{shipmentId}/exceptions/{exceptionId}` |
| Sign-in/access denied | Delegate sign-in to the chosen identity provider; show an explicit no-access state. | Identity provider; API requests are made only with approved authorization. |

The initial web client does not manually create carrier tracking events. Those enter through authenticated integrations; manual correction behavior must be separately specified and audited.

## Main interaction flow

1. The user signs in and reaches the shipment list.
2. The user searches by shipment identifier or reference, optionally filters by status, and selects a result.
3. The detail screen shows shipment status and planned movement separately from the chronological observed-event timeline.
4. An authorized operations user can edit planned stops; changes are submitted to the API and reflected only after server confirmation.
5. If an exception is present, an authorized user reviews its provenance and can record a resolution with a required explanation.
6. API validation or conflict errors are shown in context; the client preserves safe user-entered values so the user can correct and retry.

## Interaction and presentation requirements

- Distinguish planned times from observed event times visually and in labels.
- Display timestamps with an explicit timezone context suitable to the shipment location or user preference; retain the API's absolute instant.
- Use server-returned status as authoritative. Do not synthesize lifecycle transitions in the browser.
- Provide loading, empty, validation, access-denied, not-found, conflict, and retryable-service-error states.
- Keep paginated navigation stable; do not imply that a partial result set is complete.
- Confirm exception resolution before submission and display the saved actor/time after success.
- Provide keyboard navigation, visible focus, semantic labels, and accessible status/error announcements.
- Avoid exposing personal or sensitive integration payload data beyond the user's authorized operational need.

## API responsibilities and client behavior

- The API enforces authentication, authorization, tenant scope, validation, idempotency, domain transitions, and audit records.
- The client sends commands and renders API responses; it must not connect directly to persistence or partner systems.
- The API uses a versioned JSON contract and machine-readable errors. The contract is [openapi.yaml](../../specs/001-shipment-tracking/contracts/openapi.yaml).
- A browser retry after a timeout must not duplicate a write. The API defines idempotency for integration events; user-command retry and optimistic-concurrency policy should be selected during implementation planning.
- The browser must not store long-lived credentials in local storage. Choose an approved identity/token strategy before implementation.

## Decisions deferred

- Single-page, server-rendered, or hybrid rendering.
- Frontend framework, component library, and visual design system.
- Backend-for-frontend versus direct browser-to-API access.
- Identity provider, token renewal, role mapping, and session expiry UX.
- CORS and deployment origin topology.
- Localization, language support, and user-selectable timezone behavior.
- Whether customer-service users have a distinct read-only experience.
