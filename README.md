# WattWhere

Does my household spend more on electricity when I work from home? If so, which half-hours make the difference, and could we save money by shifting a routine?

**Status — Discovery and design.** The first [iteration](https://github.com/lc512k/wattwhere/issues) will use synthetic data. There’s no application to run yet.

## Finding expensive habits

Imagine a spike at 4:30 pm on most home-working days. If we could move 1 kWh from a 40p rate to a 15p rate, we’d save 25p each time. The meter covers the whole household, so the most useful question might be *what usually happens around then?*

The first dashboard will compare typical household costs, show half-hourly patterns and let people correct a day’s classification. Calendar plans and purchases are clues. A TfL fare alone leaves the day unknown.

## Back in the tech lead role

As an engineering director, I lead teams that use coding agents. The last time I was a tech lead, we wrote the code ourselves. I’m building WattWhere to experience that role again and see where agents change the day-to-day work.

One question I want to take back to my teams is **what does a tech lead need to decide before agents can work independently?** I’ve split [location inference](https://github.com/lc512k/wattwhere/issues/3) and [energy analysis](https://github.com/lc512k/wattwhere/issues/4) into parallel tasks. Before either starts, I want a [worked example](https://github.com/lc512k/wattwhere/issues/1) that shows how an uncertain day affects the comparison.

I set the [working agreements](AGENTS.md) and own the [architecture decisions](docs/adr/) and merge approvals. The [API discovery report](docs/discovery/001-api-feasibility.md) shows one early judgement call. Monzo records when a payment was created and settled. Neither timestamp tells us when someone travelled, so the brief explicitly rules out inferring departure times from fares.

## Planned integrations

| API | What WattWhere would use | What to watch for |
| --- | --- | --- |
| [Octopus Energy · Kraken](https://developer.oegb-kraken.energy/guides/rest/api-endpoints/) | Half-hourly meter readings, tariff agreements, unit rates and standing charges | Apply the rate in force at the time. Moving usage leaves the daily standing charge unchanged. |
| [Google Calendar · Events](https://developers.google.com/workspace/calendar/api/v3/reference/events/list) | Relevant events and optional working locations | An office meeting can have remote attendees. |
| [Monzo · Transactions](https://docs.monzo.com/#list-transactions) | Optional evidence from in-person purchases and travel payments | A fare gives no destination. Access to older history is time-limited. |

## Proposed architecture

The first version will use synthetic JSON fixtures in a single Node.js application. The dashed paths show possible future inputs for local analysis.

```mermaid
flowchart TD
    K[Octopus Energy] -.-> E
    G[Google Calendar] -.-> L
    M[Monzo] -.-> L
    F[Synthetic fixtures] --> E
    F --> L
    subgraph App[Node.js and Express]
        E[Calculate household costs] --> C[Compare days]
        L[Assess location evidence] --> C
        C --> H[Render dashboard with Handlebars]
    end
    H --> B[Browser · JavaScript and ECharts]
```

Keeping the two calculations separate prevents circular reasoning. If we used an afternoon spike to label a day as working from home, we'd bias the very comparison we want to make.

The public demo will use synthetic data only. Personal records stay local. Before connecting live accounts, we still need to confirm whether Octopus and Monzo can issue read-only credentials.
