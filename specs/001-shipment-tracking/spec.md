# Feature Specification: Shipment Tracking

**Status:** Draft  
**Last updated:** 2026-12-17

## Summary

Provide a shared operational record for a shipment and its progress from intake to delivery. Authorized operations users need to create and find shipments, record planned stops and observed tracking events, review current status, and identify exceptions.

This is the first product slice, not a commitment to a specific carrier network, optimization engine, or deployment stack.

## Goals

- Establish a canonical shipment record and a comprehensible lifecycle.
- Distinguish planned movement from observed movement.
- Capture tracking updates with source provenance and occurrence time.
- Let authorized users retrieve shipments and review their event history.
- Make integration retries safe and operational changes auditable.

## Out of scope

- Warehouse inventory, picking, packing, and labor management.
- Freight quoting, invoicing, payments, and general-ledger functions.
- Automated route optimization or autonomous dispatch.
- A commitment to a named carrier, EDI standard, or telematics provider.
- Customer self-service portals or mobile applications.

## Users and stakeholders

| User or stakeholder | Need |
|---|---|
| Operations user | Create, find, and update shipment records; understand progress and exceptions. |
| Carrier or integration source | Submit tracking observations through an authorized integration. |
| Customer-service user | Review recorded progress and communicate accurate status. |
| Platform administrator | Manage access and investigate integration or operational failures. |

## User stories

### Operate shipments through the web application

As an operations user, I want a browser-based workspace to search for shipments, review progress, and maintain planned stops so that I can manage daily work without using integration interfaces.

**Acceptance scenarios**

- Given an authorized user, when they open the shipment workspace, then they can search by shipment ID or business reference and filter by status.
- Given a matching shipment, when the user opens it, then planned stops, observed tracking events, and exceptions are presented as distinct sections.
- Given a user edits a planned stop, when the API accepts the change, then the saved plan is shown without altering the observed-event history.
- Given an API validation, authorization, or service error, when the user submits a web action, then the interface explains the failure and does not show an unsaved change as successful.

### Create and find a shipment

As an operations user, I want to create a shipment with a business reference and origin/destination so that it can be tracked consistently.

**Acceptance scenarios**

- Given valid required shipment details, when an authorized user creates a shipment, then the system assigns a stable identifier and returns the saved shipment.
- Given a request missing required details, when it is submitted, then the system identifies the invalid fields and does not create a partial shipment.
- Given a user with access to a shipment, when they search by its identifier or business reference, then matching shipment details are returned.

### Record planned movement

As an operations user, I want to record planned stops and expected times separately from actual events so that delays are visible.

**Acceptance scenarios**

- Given a shipment, when an authorized user adds or revises a planned stop, then the planned data is available without overwriting previously recorded actual events.
- Given a planned time, when it is stored, then its timezone or UTC interpretation is unambiguous.

### Ingest tracking events

As an integration source, I want to submit tracking events so that shipment progress can be updated without losing event provenance.

**Acceptance scenarios**

- Given a valid event associated with a shipment, when it is accepted, then it records event type, occurrence time, source, and server receipt time.
- Given an event is submitted again with the same source and source event identifier, when the retry arrives, then it returns the previously accepted event without creating another event.
- Given an event for an unknown shipment or an invalid payload, when it is submitted, then the system returns a clear rejection and does not associate it with another shipment.
- Given events arrive late or out of order, when they are stored, then their original occurrence times remain intact and current status follows documented transition rules.

### Review shipment progress

As an operations user, I want to view a shipment and its event timeline so that I can explain its current progress.

**Acceptance scenarios**

- Given a shipment the user is authorized to access, when its detail is requested, then its current status, planned stops, and tracking events are returned.
- Given a shipment outside the user's authorized scope, when it is requested, then access is denied without disclosing its data.

## Functional requirements

- **FR-001:** The system shall assign each shipment a stable unique identifier distinct from customer- or carrier-provided references.
- **FR-002:** A shipment shall keep planned movement data separate from observed tracking events.
- **FR-003:** Each tracking event shall include a type, occurrence time, server receipt time, source, and explicit shipment association.
- **FR-004:** Tracking ingestion shall be idempotent for a given integration source and source event identifier.
- **FR-005:** The system shall preserve event provenance and shall not silently discard or rewrite accepted event history.
- **FR-006:** Shipment lifecycle state shall follow documented, testable transition rules; tracking event type and shipment state shall remain distinct concepts.
- **FR-007:** Authorized users shall be able to retrieve a shipment by stable identifier and configured business references.
- **FR-008:** Access to shipment and event data shall be authorized according to the confirmed organization and role model.
- **FR-009:** Operational changes and manual corrections shall record actor, action, and time.
- **FR-010:** The web application shall provide authorized users with shipment search, shipment detail, planned-stop management, and exception review workflows.
- **FR-011:** The web application shall distinguish planned movement from observed tracking events and display server-confirmed shipment status.
- **FR-012:** The API shall enforce authorization and data scope for every operation; hiding a web control shall not be treated as access control.
- **FR-013:** The web client shall communicate with the platform through the versioned API and shall not access persistence or carrier systems directly.
- **FR-014:** Web workflows shall expose loading, empty, validation, access-denied, not-found, conflict, and retryable-service-error states.

## Data, privacy, and audit

Core concepts, relationships, and open modeling decisions are in [data-model.md](data-model.md). Organization boundaries, personal-data scope, retention periods, and regulatory requirements must be confirmed before implementation.

The proposed browser navigation, screens, and interaction rules are documented in the [web application model](../../docs/architecture/web-application.md). No frontend framework, rendering mode, or identity provider is selected.

## Integrations and failure behavior

- Validate external messages before acceptance.
- Distinguish retryable failures from permanent validation or authorization failures.
- Repeated delivery of the same source event must not cause duplicate effects.
- Integration outages must not erase already accepted shipment or event data.
- Initial partner protocols and delivery guarantees are intentionally unspecified.

## Non-functional requirements

Quantitative performance, availability, recovery, and scale targets are open and must be agreed before production design. The architecture baseline and decision points are documented in [the architecture overview](../../docs/architecture/README.md).

## Open questions

- Which shipment modes and operational workflows are required for the first release?
- What organization, role, and customer data-isolation model is required?
- Which carrier or customer integrations are in the first release, and what protocols do they support?
- What are the required search freshness, throughput, availability, recovery, and retention targets?
- Should delivery proof (signature, image, or document) be in the first release, and what storage/privacy rules apply?
- Are the proposed status and event values in the OpenAPI contract sufficient for the first integration?
