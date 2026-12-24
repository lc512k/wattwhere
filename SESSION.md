# WattWhere session handover

## Resume with [Issue #1 — Agree the first household cost comparison](https://github.com/lc512k/wattwhere/issues/1)

Start with one question for the tech lead. **Should the headline compare whole-day household electricity costs or just working hours?** A whole day captures evening routines. Working hours narrow the comparison but may miss expensive peaks.

Keep the conversation short and take one decision at a time. Stay in design until the lead approves implementation.

## Where we stopped

The [architecture decisions](docs/adr/), [API research](docs/discovery/001-api-feasibility.md) and [seven-issue backlog](https://github.com/lc512k/wattwhere/issues) are in place. No application code or live integrations yet.

The [project](README.md) pairs a practical goal, finding household routines worth shifting to cheaper periods, with a return to hands-on technical leadership using coding agents. Follow the [working agreements](AGENTS.md).

## Before handing off to implementation

- Agree the date range, meaning of typical spend, minimum sample and treatment of incomplete or uncertain days.
- Sketch the comparison and half-hourly drill-down. Work through synthetic totals, including a case with too few comparable days.
- Agree fixture and report fields. Then review [Issue #2](https://github.com/lc512k/wattwhere/issues/2) before splitting inference and cost analysis into parallel tasks.

Use synthetic data only. Keep location evidence independent of electricity usage. A TfL fare alone leaves the day unknown. Read-only credentials for Octopus and Monzo remain unconfirmed.

At the next stopping point, refresh this handover with the current issue, decisions and first open question.
