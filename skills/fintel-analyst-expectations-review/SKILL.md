---
name: fintel-analyst-expectations-review
description: Reconcile analyst price targets, rating distributions, fiscal-period forecasts and estimate dispersion for one stock. Use for consensus and disagreement analysis; compare retained consensus receipts for a specified fiscal target.
---

Provide research support only. Do not provide personalized investment advice.

Use Fintel’s authenticated MCP tools for this public-data research workflow. Inspect tool availability and entitlement results before analysis. If required tools fail or are unavailable, explain the missing coverage; do not replace them with model memory. Successful empty results support only limited coverage claims. Use public research tools for this task; private account reads and mutations are unnecessary.

Resolve the listing with `fintel_search_securities`, then retrieve `fintel_get_security_price_targets`, `fintel_get_security_analyst_ratings`, `fintel_get_security_forecast` and `fintel_get_security_analyst_estimates`.

Explain consensus, target dispersion, rating distributions, forecast growth, analyst coverage, contradictory evidence and limitations. Preserve the source listing when secondary listings resolve to a primary listing. Distinguish forecast fiscal period, rating period, target record/update date and retained estimate receipt date; missing snapshot evidence remains unknown. Preserve fiscal/calendar reconciliation and quarantine statuses rather than inferring issuer period ends from provider dates.

Treat targets as analyst opinions. Preserve unknown target horizons, currency and counts.
For recent revision signals on a resolved US common stock or ADR, call
`fintel_get_security_estimate_revision_signals` with `country` set to `US`, the exact
`symbol`, and the requested `metric` (`eps` or `revenue`) and `frequency`
(`annual` or `quarterly`). The tool returns 7-, 30- and 90-day comparisons for the
selected forward fiscal target. Keep missing baselines visible and label the fiscal target
and receipt dates. For another target or a custom date window, use retained receipt history.

Use `fintel_get_security_analyst_estimate_revisions` to compare retained consensus receipts for
the same metric, fiscal target, frequency, currency and accounting basis. For a requested date
window, verify and date both usable endpoints or report the missing baseline. Receipt dates mark
collection. Changes in ratings or analyst counts cannot establish estimate revisions.

Example: “How optimistic is analyst consensus for US:ABC, and where do analysts disagree?”

Write in the user’s language. Cite material observations with their source dates and clearly identify missing metadata.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel_get_recurring_research_workflows` for `analyst-estimate-revision-monitor` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
