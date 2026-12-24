# Discovery 001 — Can we compare household costs by day type?

Start with synthetic readings, tariff periods and ordinary calendar events. Keep Monzo optional. The research agent reviewed public documentation only. No live account behaviour has been tested.

## Provider findings

- [Octopus Kraken](https://developer.oegb-kraken.energy/guides/rest/api-endpoints/) exposes meter identifiers and dated tariff agreements through the authenticated account endpoint. Follow pagination for half-hourly consumption and prices. Match each interval to its applicable tariff and rate in UTC, then group by Europe/London date. Count the standing charge once per day and exclude it from savings for shifting usage.
- [Google Calendar](https://developers.google.com/workspace/calendar/api/v3/reference/events/list) supports read-only access to owned events. Expand recurring events and follow page tokens, even after an empty page. [Working locations](https://developers.google.com/workspace/calendar/api/guides/calendar-status) depend on calendar eligibility and usage. An ordinary event can indicate a plan. Attendance remains uncertain.
- [Monzo](https://docs.monzo.com/#list-transactions) allows full history for five minutes after authentication, then the last 90 days. Paginate transactions and request merchant details only if needed. The Developer API restricts who can use an integration. Keep it out of the public demo.

## Proposed synthetic acceptance examples

| Evidence | Expected interpretation |
|---|---|
| TfL payment alone | Unknown. A non-work journey could produce the same charge. |
| No transactions or events | Unknown. Missing evidence cannot establish presence at home. |
| Office meeting and independent in-person purchase near the office | Likely office during the relevant window. Explain both signals. |
| Home-working plan and conflicting office evidence | Show the conflict and ask for confirmation. |

Keep meter readings out of location classification. Using a consumption spike to label a day and then reporting that spike as characteristic of that label would bias the comparison.

For a synthetic 1 kWh spike, shifting the same energy from 40p/kWh to 15p/kWh would save 25p if the whole spike were movable. Ask what was happening before recommending a change. Leave the cause unknown until confirmed.

## Follow-up review and open risks

The agent found no documented read-only credential guarantee in [Kraken REST authentication](https://developer.oegb-kraken.energy/guides/rest/rest-api-basics/) or [Monzo Developer OAuth](https://docs.monzo.com/#authentication). Restricting requests to GET leaves the token's underlying permissions unchanged. [Monzo Open Banking](https://docs.monzo.com/open-banking) documents transaction read permissions for licensed third parties. Verify permissions before connecting live accounts.

[Monzo timestamps](https://docs.monzo.com/#transactions) describe financial events. Neither creation nor settlement establishes a journey time, destination or purpose. A [Calendar event location](https://developers.google.com/workspace/calendar/api/v3/reference/events) is optional free text. An accepted hybrid meeting with a room and a TfL payment could still mean remote attendance followed by a social trip.

Before relying on inferred labels, compare them with independently confirmed days and report both incorrect labels and the proportion left unknown. Synthetic fixtures test rules but cannot establish real-world accuracy.
