# Logistics Operations Platform

A spec-driven project foundation for a logistics operations platform. The initial product scope covers shipment intake, planning, execution, tracking, and exception handling across shippers, operations teams, and carriers.

This repository currently contains product and architecture specifications; it does not yet contain a deployable application or commit to a programming language, cloud provider, or database.

## Project layout

- `.specify/memory/constitution.md` — project principles and constraints.
- `.specify/templates/` — reusable templates for specifications, plans, and task breakdowns.
- `specs/` — feature-level requirements, plans, research, contracts, and implementation tasks.
- `docs/architecture/` — system context, components, domain model, and key decisions.

## Spec-driven workflow

Use the Specify commands in this order, reviewing each artifact before moving to the next:

1. `/speckit.constitution` — define or update engineering principles in `.specify/memory/constitution.md`.
2. `/speckit.specify` — define the feature's user-facing requirements and acceptance criteria.
3. `/speckit.clarify` — resolve ambiguous requirements and record decisions.
4. `/speckit.plan` — create the technical implementation plan.
5. `/speckit.tasks` — break the approved plan into verifiable implementation tasks.
6. `/speckit.analyze` — check consistency across the specification, plan, and tasks.
7. `/speckit.implement` — implement the approved tasks.

Keep the generated feature artifacts together under `specs/`. The templates in `.specify/templates/` provide this repository's starting formats; update them when project-wide artifact conventions change.

## Initial feature

[`specs/001-shipment-tracking/spec.md`](specs/001-shipment-tracking/spec.md) defines the first product slice. Its plan, research, conceptual data model, task breakdown, and proposed OpenAPI contract live alongside it.

## Architecture

Start with the [architecture overview](docs/architecture/README.md), including the [web application model](docs/architecture/web-application.md). Decisions that affect implementation are recorded in [ADRs](docs/architecture/decisions/).

## Status

This is a product and architecture starter. Before implementation, confirm the MVP boundaries, service-level objectives, deployment constraints, tenant model, and integration partners with stakeholders.
