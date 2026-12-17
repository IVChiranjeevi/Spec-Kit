# ADR-0002: Preserve tracking-event provenance

- **Status:** Accepted
- **Date:** 2026-12-17

## Context

Carrier and customer observations can arrive late, more than once, or out of order. An operational status without the evidence and source behind it is difficult to investigate or correct.

## Decision

Represent tracking observations as attributable records with event type, occurrence time, receipt time, and source. Apply an explicit idempotency rule to repeated integration submissions. Keep planned movement separate from observed events, and define shipment-state rules independently.

## Consequences

- The system can explain why a shipment's operational view changed.
- Integrations must provide or be assigned a stable deduplication identity.
- Event retention and correction/deletion policy must be agreed before production.
- The decision does not require event sourcing for every part of the application.
