# Conceptual Domain Model

**Status:** Proposed; validate against first-release workflows.

This model describes business concepts, not a database schema. Identifiers, cardinality, ownership, and retention rules remain implementation decisions unless called out below.

## Core concepts

| Concept | Meaning |
|---|---|
| Shipment | The tracked movement of goods under an operational record. Has a platform identifier and may have multiple external references. |
| Shipment reference | Identifier issued by a customer, shipper, carrier, or other source, qualified by its issuing party/source. |
| Party | An organization or role in the movement, such as shipper, consignee, carrier, or broker. |
| Location | A named origin, destination, facility, or stop, potentially with address and geospatial details. |
| Planned stop | An expected visit or milestone with sequence and optional planned time window. Mutable while planned; does not replace actual observations. |
| Tracking event | An observation or milestone reported by a source, with event type, occurrence time, receipt time, source, and optional location/details. Historical facts should be retained. |
| Shipment state | A user-facing operational summary governed by explicit lifecycle rules. It is not the event type and must not obscure the underlying event timeline. |
| Exception | A condition requiring attention, with type, status, timestamps, provenance, and optional resolution details. |
| Audit entry | A record of a consequential user or system action, including actor/source, action, time, and affected entity. |

## Relationships (conceptual)

```mermaid
erDiagram
    SHIPMENT ||--o{ SHIPMENT_REFERENCE : has
    SHIPMENT ||--o{ PLANNED_STOP : plans
    SHIPMENT ||--o{ TRACKING_EVENT : records
    SHIPMENT ||--o{ EXCEPTION : may_raise
    SHIPMENT }o--o{ PARTY : involves
    PLANNED_STOP }o--o| LOCATION : identifies
    TRACKING_EVENT }o--o| LOCATION : observes_at
    SHIPMENT ||--o{ AUDIT_ENTRY : changes
```

The party-to-shipment relationship needs a role (for example shipper or carrier); it is shown as many-to-many for conceptual clarity. Exact keys and whether stops/events may reference an unresolved location are open modeling questions.

## Lifecycle guidance

- Define valid shipment transitions as explicit domain rules with tests.
- Treat the event timeline as the evidence; current status is a summary or controlled state, not a substitute for event history.
- Permit late and out-of-order observations without changing their original occurrence timestamps.
- Distinguish cancellation, delivery completion, and exceptions; their rules require product agreement.
- Corrections should be attributable and preserve the original accepted observation where legally and operationally appropriate.

## Modeling decisions to resolve

- Shipment versus consignment/order boundaries and whether one order can produce multiple shipments.
- Reference uniqueness scope and collision handling.
- Event deduplication key per integration and retention window.
- Exception creation, assignment, escalation, and closure policy.
- Organization/tenant ownership and sharing across partners.
- Handling of addresses, geocoordinates, proof-of-delivery documents, and personal data.
- Retention, deletion, and legal-hold requirements for events and audit history.
