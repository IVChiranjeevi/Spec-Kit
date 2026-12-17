# Research: Shipment Tracking

**Status:** Initial discovery; no partner or technology decisions have been validated.

## Purpose

Record assumptions and questions that affect the shipment-tracking specification and implementation. This document does not claim external industry research or confirmed stakeholder decisions.

## Findings and design constraints

### Separate planned data from observed data

Planned stops and estimated times can change as operations evolve. Tracking observations describe what a source reported and when it occurred. Combining these into one mutable status record would lose the distinction needed to explain delays and reconcile integrations.

**Direction:** Store plans separately from observations; preserve event source, occurrence time, and server receipt time.

### External tracking delivery must tolerate retries and reordering

The feature must handle duplicate submissions and events arriving later than their occurrence time. Partner-specific delivery guarantees are unknown.

**Direction:** Require stable source identity plus source event identity for deduplication. Retain event time independently from ingestion time. Reject conflicting content for an already-used key rather than silently replacing accepted data.

### Current shipment status needs explicit rules

An event such as `arrived` may describe a stop or facility and does not always determine an overall shipment lifecycle state. The product has not yet agreed cancellation, split shipment, transfer, or exception semantics.

**Direction:** Keep event types separate from shipment status. Confirm lifecycle rules and encode them as tested domain transitions before implementation.

### Technology and service-level targets are unresolved

The repository does not establish a language, runtime, cloud, database, traffic profile, recovery target, or compliance requirement.

**Direction:** Keep this plan platform-neutral. Gather constraints and document technology selection in an ADR before production implementation.

## Decisions needed from stakeholders

| Question | Why it matters | Owner/status |
|---|---|---|
| What is the organization/tenant boundary and which roles may read or update shipments? | Determines data isolation and authorization model. | Product/security — open |
| Which carrier/customer integrations are in the MVP? | Determines authentication, message formats, identifier quality, and delivery guarantees. | Product/integrations — open |
| What are canonical shipment statuses and allowed transitions? | Determines status projection and operational UX. | Operations/product — open |
| What source event identifier and conflict policy can each integration provide? | Determines reliable deduplication. | Integrations — open |
| What are availability, latency, throughput, recovery, and retention targets? | Constrains storage, deployment, and operations. | Product/operations — open |
| Are location, contact, or proof-of-delivery personal data in scope? | Determines privacy, retention, and access controls. | Product/legal — open |

## Assumptions to validate

- Shipment and tracking events have stable platform identifiers.
- Event sources can be authenticated and mapped to an integration identity.
- RFC 3339 timestamps with offsets are acceptable at API boundaries.
- Pagination is required for shipment searches and event timelines.
- A duplicate event submission should return the original accepted event; a payload conflict under the same idempotency identity should be rejected.
