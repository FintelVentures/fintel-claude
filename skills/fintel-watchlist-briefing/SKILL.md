---
name: fintel-watchlist-briefing
description: Create a dated digest of meaningful developments for a requested Fintel watchlist or supplied securities. Use watchlist-triage to prioritize an investigation queue.
---

# Watchlist briefing

Provide research support only. Do not provide personalized investment advice.

1. Establish the list or securities and lookback. For a personal list, use
   `fintel_list_stock_lists`, `fintel_get_stock_list` and `fintel_list_stock_list_items`
   with the returned list ID. Clarify ambiguous names and verify membership coverage. Keep
   personal list content private. For a team watchlist, resolve the named team with
   `fintel_list_teams` and read `fintel_get_team_stock_lists` for that team ID.
2. For a saved personal list, use `fintel_get_stock_list_filings`,
   `fintel_get_stock_list_insiders` and `fintel_get_stock_list_owners` for that list.
   Preserve tool windows and follow returned pagination where needed. For supplied or team tickers,
   resolve each with `fintel_search_securities` and use `fintel_get_securities_changes`
   or `fintel_get_security_changes` for retained events. Use compatible per-security ownership
   and insider reads as needed. Current membership is not a historical snapshot.
3. Add upcoming earnings or dividends when requested. To rank recent estimate revisions across
   an owned watchlist, use `fintel_get_watchlist_estimate_revision_rankings` with its
   `watchlist_id`, one `metric` (`eps` or `revenue`), one `frequency` (`annual` or
   `quarterly`), `window_days` (7, 30 or 90) and `direction` (`up` or `down`).
   Report the fiscal targets, receipt dates and coverage exclusions for current US members.
   For supplied or team tickers, or a custom fiscal target or date window, pass the resolved
   listings to `fintel_get_securities_changes` with the
   `estimate_revisions` family. Batch within the tool's listing limit using the same date window
   and follow `next_args` in the response's `meta` section. Match returned records to the requested fiscal targets.
   Require paired receipts and surface missing endpoints. Keep personal list membership within
   the private briefing. Filing, holding and trade dates describe different events.
   An empty or truncated read does not establish unchanged conditions.
4. Distinguish material changes from successfully examined evidence with no material change and
   omitted or unverified coverage. Report examined versus requested listings, dates, and key gaps.
   When membership or consolidated evidence fails, label the report partial.

## Deliver the digest

Create a Markdown report or Claude artifact. For a personal list, use an output
whose visibility remains private to the current session. If that visibility cannot be established,
render the digest in the private chat. Show the lookback, requested and examined counts, the most
important developments, a dated table by listing and the next events or checks. Cite material
facts beside each row. Follow the user's format or chat-only preference. If file and artifact tools
are unavailable, render the digest in chat. Link any generated deliverable in a short chat summary.
Account actions require a separate request through `fintel-research-actions`.

**Sample (fictional)**

> **Research watchlist · 30 Nov–4 Dec 2026 · 3 of 4 listings examined**
>
> | Listing | Development | Follow-up |
> | --- | --- | --- |
> | US:EXM | 2 Dec filing disclosed a new credit facility | Check terms in the filing |
> | US:DMO | No material change in examined filings and insider reports | Next earnings estimated for February |
> | US:TST | Ownership read unavailable | Prior holdings are the last verified observation |
>
> One listing was omitted from the returned coverage. The digest covers observable developments.

For ongoing research, use `fintel_get_recurring_research_workflows` where available for the
watchlist-intelligence cadence. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup.

## Optional US options activity

If positioning matters, use `fintel_get_security_options_activity` for material US names already in scope. Compare dated volume percentiles and flag concentrated activity. Avoid a market-wide scan or a call for every holding by default. Keep private list membership out of public queries.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.
