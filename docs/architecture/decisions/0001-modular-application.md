# ADR-0001: Start with modular application boundaries

- **Status:** Accepted as the logical starting point; deployment choice remains open
- **Date:** 2026-12-17

## Context

The product needs shipment management, tracking ingestion, visibility, exception handling, and partner integration. Workload scale, team ownership, runtime, hosting, and operational constraints are not yet known.

## Decision

Define clear domain modules and contracts first. Do not require independently deployed microservices for the initial design. Select deployment topology during implementation planning using confirmed requirements.

## Consequences

- The initial system can avoid network and operational complexity between closely related capabilities.
- Module boundaries must be enforced in code and reviewed as features are added.
- Independent deployment, scaling, or failure isolation may justify extracting a module later.
- This ADR does not prescribe a language, framework, database, or cloud provider.
