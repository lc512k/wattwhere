# ADR-002 — Hosting and persistence

**Status** Accepted

## Context

WattWhere needs a hosted Express application that supports a public demo and lets us practise securing a private dashboard. The initial hosting budget is zero.

## Decision

Deploy Express as a Render web service. Start with synthetic JSON fixtures so the demo runs without a database or API credentials.

When the hosted application needs durable storage, use managed PostgreSQL on Neon. SQL suits comparisons across meter readings, tariff periods and location evidence. ADR-003 governs which data may leave the local machine.

## Alternatives considered

- SQLite works locally, but Render's free web service filesystem can lose changes on restart or redeployment. A persistent disk would add cost.
- Vercel supports Node.js functions. Render's conventional web service model more closely matches how we run Express locally.

## Consequences

- Deployments can replace the application without replacing the database.
- Free services may pause when idle, so the first request can be slow.
- Check current quotas and pricing before deployment. Revisit the design if the workload would incur charges.
