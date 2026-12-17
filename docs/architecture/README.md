# Architecture Overview

**Status:** Proposed logical architecture  
**Scope:** Initial Logistics Operations Platform  
**Last updated:** 2026-12-17

## Context

The platform coordinates shipment records and operational visibility across shipper/customer systems, logistics operations staff, and carrier or tracking sources. It accepts commands and external observations, validates and records them, and presents an authorized operational view.

The design is intentionally technology-neutral. Language, runtime, database, cloud, messaging platform, and deployment topology are decisions for implementation planning after scale, team, integration, and operational constraints are known.

## System context

```mermaid
flowchart LR
    Ops[Operations users]
    Web[Browser web application]
    Customer[Customer or shipper systems]
    Carrier[Carrier and tracking systems]
    Admin[Platform administrators]
    API[Versioned API]
    Domain[Shipment, tracking, and exception modules]
    Store[(Operational data store)]
    Identity[Identity provider]
    Notify[Optional notification service]

    Ops -->|HTTPS| Web
    Admin -->|HTTPS| Web
    Web -->|Versioned JSON API| API
    Customer -->|Authorized API integration| API
    Carrier -->|Tracking observations| API
    API --> Domain
    Domain <--> Store
    Web <-->|Sign-in and identity claims| Identity
    API <-->|Token validation and policy| Identity
    Domain -->|Optional exception notifications| Notify
```

The browser application is the primary human-facing operations interface. It calls the versioned API over HTTPS and does not connect directly to persistence or carrier systems. External notification delivery is optional and is not required for the initial source-of-truth workflow. All external inputs must be authenticated as appropriate, validated, and attributable to a source.

## Proposed logical components

Begin with a **modular application boundary**: domain capabilities have clear ownership and interfaces, while deployment may remain a single application until scale or team ownership provides evidence for splitting it. This avoids early distributed-systems complexity without coupling domain modules.

| Component | Responsibility |
|---|---|
| Web application | Shipment search, creation, planned-stop management, shipment detail, event timeline, and exception review for authorized users. |
| API | Versioned JSON boundary for browser clients and external integrations; authentication/authorization enforcement, validation, pagination, and stable error/response contracts. |
| Shipment management | Shipment identity, references, lifecycle rules, and planned movement. |
| Tracking ingestion | Source authentication, payload normalization, idempotency, and event provenance. |
| Visibility and search | Read models for shipment status, timelines, and operational queries. |
| Exception management | Exception lifecycle, assignment or ownership if needed, and auditable resolution exposed to authorized web users. |
| Access and audit | Authorization policy enforcement and append-oriented audit records for sensitive operations. |
| Integration adapters | Partner-specific protocol translation isolated from core domain concepts. |

These are logical boundaries, not a prescribed microservice count. Keep partner-specific mapping outside the shipment and tracking domain rules.

## Data flow

1. A user signs in through the selected identity provider and opens the browser application.
2. The browser requests shipment data and submits user actions through the versioned API using an approved access-token flow.
3. The API validates identity, request data, and access scope; the relevant domain module applies business rules.
4. The accepted change and its audit record are persisted consistently.
5. A tracking adapter authenticates and validates an observation, applies the deduplication rule, and records the event with source and timestamps.
6. The shipment's operational view is updated according to explicit lifecycle rules; the event history remains available.
7. The browser presents planned stops, observed events, and exceptions as distinct information.
8. Optional outbound notifications are derived from accepted state changes; notification failure must not invalidate the shipment transaction.

The initial implementation should favor consistency and a durable record of accepted events. A separate message broker or asynchronous projection is only needed when measured scale, integration behavior, or availability goals justify it.

## Web and API boundary

The browser client owns presentation, navigation, and interaction state. The API owns validation, authorization, domain transitions, persistence, idempotency, and audit. The client must not infer authorization from a hidden control or treat a locally displayed status as authoritative.

The API contract for the first web workflows is documented in [the shipment tracking OpenAPI contract](../../specs/001-shipment-tracking/contracts/openapi.yaml); screen and interaction behavior is in [the web application model](web-application.md). Authentication provider, frontend rendering mode, token storage/renewal, API hosting topology, and cross-origin policy remain implementation decisions. Do not store long-lived credentials in browser local storage.

## Cross-cutting requirements

- **Security:** Authenticate browser users and integration sources; authorize every operation; scope data by the confirmed organization model; protect secrets and sensitive payloads.
- **Auditability:** Attribute manual changes and integration observations. Preserve event occurrence time separately from ingestion time.
- **Reliability:** Define idempotency, retryable failures, and recovery before enabling external writes.
- **Time:** Store event instants consistently (normally UTC) and retain timezone context for planned/local times where needed.
- **Observability:** Emit structured logs, metrics, and traces with correlation identifiers; avoid logging credentials or unnecessary personal data.
- **Evolution:** Version external contracts and isolate partner mapping from canonical domain records.

## Deployment and quality attributes

No hosting or topology is prescribed yet. The feature specification must establish quantified availability, latency, throughput, recovery, retention, and data-residency needs before production deployment choices are made.

## Decision records

- [ADR-0001: Start with modular boundaries](decisions/0001-modular-application.md)
- [ADR-0002: Preserve source tracking events](decisions/0002-event-provenance.md)

## Related documents

- [Domain model](domain-model.md)
- [Web application model](web-application.md)
- [Shipment tracking specification](../../specs/001-shipment-tracking/spec.md)
- [Shipment tracking plan](../../specs/001-shipment-tracking/plan.md)
- [Shipment tracking data model](../../specs/001-shipment-tracking/data-model.md)
