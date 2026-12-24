# ADR-003 — Authentication and privacy

**Status** Accepted

## Context

Combining household electricity readings, calendar entries and purchases can reveal personal routines. Visitors should be able to explore WattWhere without access to anyone's records.

## Decision

- Serve the public demo without login using only synthetic fixtures. Give it no live API credentials or access to private storage.
- Use Google Sign-In through OpenID Connect for the private dashboard. Verify the identity and restrict access to the owner's Google account on every private route.
- Request Calendar access separately when the owner connects it. Use only read access for Calendar, Octopus and Monzo.
- Keep personal source data local and retain only what the analysis needs. Keep personal records, credentials and tokens out of Git, logs and test artefacts.

## Alternatives considered

Managing passwords ourselves would add credential storage and account recovery responsibilities. Google Sign-In delegates those tasks while WattWhere retains control over who can access private routes.

## Consequences

Test that anonymous visitors and other Google accounts cannot access private routes. Test that the demo works with live integrations disabled.

Use synthetic data to exercise the hosted dashboard until we agree which, if any, personal data or derived summaries may leave the local machine.
