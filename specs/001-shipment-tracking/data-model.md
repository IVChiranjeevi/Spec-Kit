# Data Model: Shipment Tracking

**Status:** Conceptual; validate cardinality and tenancy before implementation.

This is a domain model, not a physical database schema. Field types and constraints in the API contract are proposed interface requirements; persistence details remain open.

## Entities

### Shipment

- Stable platform identifier.
- Lifecycle status governed by domain transition rules.
- Creation and last-update instants.
- References to parties and external identifiers.
- Planned stops and observed tracking events are associated records, not interchangeable fields.

### Shipment reference

- Issuing source or party.
- Reference value.
- Reference type where needed.
- Uniqueness scope must be decided (for example per issuing source and organization).

### Planned stop

- Stable identifier within its shipment.
- Sequence or business role (origin, intermediate, destination).
- Location reference or location details.
- Optional planned arrival/departure time windows with explicit timezone interpretation.
- Mutable planning data; changes are auditable where operationally significant.

### Tracking event

- Stable platform identifier and shipment identifier.
- Event type and occurrence instant supplied by the source.
- Server receipt instant.
- Authenticated source identity and source event identifier.
- Optional location and non-sensitive details.
- Deduplication identity: `(source identity, source event identifier)`.
- Accepted event history is preserved; corrections must be explicit and attributed.

### Audit entry

- Affected entity and action.
- Actor or authenticated integration identity.
- Action time and correlation identifier.
- Minimal change context needed for investigation; avoid unnecessary sensitive payload copies.

### Exception

- Stable identifier, shipment identifier, type, and open/resolved status.
- Creation time, source, and non-sensitive operational description.
- Optional resolution explanation, resolver identity, and resolution time.
- Original exception details remain available after resolution; full assignment/escalation rules are open.

## Relationships

```mermaid
erDiagram
    SHIPMENT ||--o{ SHIPMENT_REFERENCE : has
    SHIPMENT ||--o{ PLANNED_STOP : plans
    SHIPMENT ||--o{ TRACKING_EVENT : records
    SHIPMENT ||--o{ EXCEPTION : may_raise
    SHIPMENT }o--o{ PARTY : involves
    SHIPMENT ||--o{ AUDIT_ENTRY : changes
```

Party roles (shipper, consignee, carrier, broker) and exact cardinality are open. Exception assignment and escalation are not yet specified.

## Proposed API status values

- Shipment: `planned`, `in_transit`, `delivered`, `cancelled`.
- Tracking event examples: `shipment_created`, `picked_up`, `departed`, `arrived`, `out_for_delivery`, `delivered`, `exception`, `other`.

These are initial contract values, not validated business vocabulary. Confirm transition rules and integration mapping before implementation; allow documented forward-compatible handling where appropriate.

## Open modeling decisions

- Whether one customer order may contain multiple shipments and how legs/consignments are represented.
- Reference uniqueness scope and collision handling.
- Event-source identity provisioning and idempotency-key retention window.
- Exception creation, assignment, escalation, and closure.
- Web-user identity, role mapping, and organization-scoped visibility.
- Organization/tenant ownership and cross-party sharing.
- Address, geocoordinate, proof-of-delivery, and personal-data handling.
- Retention, deletion, and legal-hold policy for tracking and audit history.
