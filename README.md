# WattWhere

Does my household spend more on electricity when I work from home? If so, which half-hours make the difference, and could we save money by shifting a routine?

**Status — Discovery and design.** The first [iteration](https://github.com/lc512k/wattwhere/issues) will use synthetic data. There’s no application to run yet.

## Finding expensive habits

Imagine a spike at 4:30 pm on most home-working days. If we could move 1 kWh from a 40p rate to a 15p rate, we’d save 25p each time. The meter covers the whole household, so the most useful question might be *what usually happens around then?*

The first dashboard will compare typical household costs, show half-hourly patterns and let people correct a day’s classification. Calendar plans and purchases are clues. A TfL fare alone leaves the day unknown.

## Learning to lead delivery with coding agents

I’m using WattWhere to practise deciding what to delegate, how to check the evidence and when to challenge a recommendation. I own product priorities, architecture decisions and merge approval.

One early example came from [researching Octopus, Google Calendar and Monzo](docs/discovery/001-api-feasibility.md). A research agent found that Monzo exposes payment timestamps but couldn’t establish when a journey took place. That became a [testable requirement](https://github.com/lc512k/wattwhere/issues/3) for handling uncertain days.

- [Architecture decisions](docs/adr/) record the choices and trade-offs.
- [Working agreements](AGENTS.md) set out what agents can decide independently.
- [The first design task](https://github.com/lc512k/wattwhere/issues/1) asks what counts as a fair comparison.
