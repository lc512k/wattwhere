# ADR-001 — Application architecture and technology stack

**Status** Accepted

## Context

WattWhere is a personal energy analytics application and a vehicle for learning agent-assisted software delivery.

The architecture should favour readability, maintainability, minimal dependencies and incremental development. The technical lead must be able to understand and challenge agent-generated code.

## Decision

Adopt a modular monolith with server-rendered HTML and progressive enhancement.

| Component | Technology |
|---|---|
| Runtime | Node.js 24 LTS |
| Language | JavaScript (ES modules) |
| Package management | npm |
| Web framework | Express 5 |
| Templating | Handlebars |
| Styling | Plain CSS |
| Visualisation | Apache ECharts |
| Unit and integration testing | Node.js built-in test runner |
| End-to-end testing | Playwright |

## Alternatives considered

- **React** — unnecessary complexity for the initial dashboard.
- **TypeScript** — deferred to reduce tooling and learning overhead.
- **Static site generation** — less suited to authenticated, interactive data access.

## Consequences

- A single application to develop, test and deploy.
- Minimal frontend tooling.
- Greater reliance on automated tests and runtime validation without static typing.
- Client-side state management may require reconsideration as interactivity grows.
