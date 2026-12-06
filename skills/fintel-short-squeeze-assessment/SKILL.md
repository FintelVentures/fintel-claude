---
name: fintel-short-squeeze-assessment
description: Create a short-squeeze scorecard for one stock using short interest, borrowing conditions and price and volume evidence. Use for security-level squeeze research.
---

# Short-squeeze assessment

Provide research support only. Do not provide personalized investment advice.

1. Resolve the listing with `fintel_search_securities`. Ask if ambiguous and reuse the returned
   country, symbol and company name. Check live schemas and entitlement results.
2. Fetch bounded observations from `fintel_get_short_interest`, `fintel_get_borrow_rate` and
   `fintel_get_price_bars`. Compare reported short shares and days to cover, borrow fee and
   provider-specific inventory, and dated price and volume. Short float requires a sourced,
   compatible float denominator. Keep settlement dates, lending timestamps and market sessions
   distinct. Sampled intraday IEX volume and consolidated daily volume have different coverage.
3. Use `fintel_get_short_volume` or `fintel_get_fails_to_deliver` only for relevant context.
   Short-sale volume measures shares traded and marked short. FTDs do not establish illegal
   activity or a forced-buy date. If using `fintel_get_last_price`, distinguish a dated EOD fallback from a
   retained trade. Keep stale prices and newer daily bars on their own dates.
4. Assess crowding, borrow pressure and price confirmation separately. Give counterevidence and
   the next observation that could change the view. High short interest alone gives no squeeze
   timing or probability. Label denied, stale or incomplete reads and keep missing inputs blank.

## Deliver the scorecard

Create a Markdown file or Claude artifact with a dated scorecard and source links. For each signal
show its observation date, value, interpretation and coverage. Add a dated price/volume chart if
enough comparable daily bars are available and the host supports charting. Respect the user's
format or chat-only preference. If file and artifact tools are unavailable, show the report in
chat and say where it is. Link the deliverable in a short chat summary. Use
`fintel-research-actions` only if the user separately requests account actions.

**Sample (fictional)**

> **Example Industries (US:EXM) · Short-squeeze scorecard · 4 Dec 2026**
>
> Crowding is elevated. Borrow and trading evidence give mixed support.
>
> | Signal | Observation | Read |
> | --- | --- | --- |
> | Crowding | 12.4M short shares and 5.1 days to cover, 30 Nov settlement | Elevated versus the prior settlement |
> | Borrow | Fee fell from 9% to 6% at the same provider, 3 Dec | Pressure eased |
> | Trading | Price rose 4% on 0.8× its prior 20-session average volume, 3 Dec | Limited volume confirmation |
>
> **Recheck** if borrow costs rise and the stock breaks its recent high on stronger volume.

For ongoing research, use `fintel_get_recurring_research_workflows` where available for the
short-squeeze radar or securities lending cadence.
