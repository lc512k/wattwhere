# Working on WattWhere

WattWhere compares household electricity consumption across days with different location evidence. The tech lead is also learning to direct and review agent-assisted delivery.

## Engineering principles

- Follow accepted decisions in `docs/adr/`.
- Write readable, idiomatic JavaScript. Prefer built-in platform capabilities.
- Keep analysis independent of presentation and external APIs.
- Avoid unrelated refactoring and speculative abstractions.

## Decision-making

Make routine implementation decisions independently. Seek tech-lead approval before changing architecture, shared data contracts, scope or how personal data is stored or processed.

Get approval for every new dependency, including development tools. Explain what problem it solves, what built-in alternatives exist and what trade-offs it introduces.

Keep updates short and present one decision at a time.

## Quality

- Write automated tests for new behaviour and run the affected tests before submission.
- Cover relevant edge cases such as daylight saving transitions, missing readings, conflicting evidence, pagination and API failures.
- Report what passed, failed or went untested. Never claim checks you did not run.

## Privacy and interpretation

- Use only synthetic data in development, tests and demos. Keep personal data local.
- Keep personal records, credentials and tokens out of Git, logs and test artefacts.
- Use read-only access to external data sources.
- Explain the strength of location evidence and preserve unknowns. Never infer exact departure times from TfL charges or attribute household usage to one person.

## Delivery

- Keep changes small and independently reviewable. Reference acceptance criteria where available.
- Explain significant decisions and trade-offs. Present independent review findings for the tech lead to assess before acting on them.
- Never merge without explicit tech-lead approval.
