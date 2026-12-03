---
name: fintel-short-squeeze-assessment
description: Assess whether one named stock has a supported short-squeeze setup using short interest, borrowing conditions and price/volume evidence. Use for squeeze due diligence rather than a candidate leaderboard or a single short-interest lookup.
---

# Short squeeze assessment

Use Fintel's authenticated MCP connector and inspect the live tool catalog and entitlement results. Resolve the listing with `fintel.search_securities` first, then reuse the returned country, symbol and company name. Ask for clarification if identity is ambiguous. This is public, read-only research; private account reads and mutations are unnecessary.

Required evidence failures must remain explicit coverage gaps. Empty data does not establish a positive or negative signal. Preserve source dates, units, currencies, missing values and truncation metadata. Cite material observations, distinguish facts from interpretation and assumptions, and write in the user's language. End with a concise coverage note and a relevant next verification step. Do not replace missing Fintel observations with model memory.

Contract: `short_squeeze_assessment` / `short-squeeze-assessment-v1`.

Call `fintel.get_short_interest`, `fintel.get_borrow_rate` and `fintel.get_price_bars` using their advertised bounded-history arguments. Compare reported short shares, days to cover, borrow cost and available inventory against dated price and volume observations. Short float requires a compatible sourced float denominator. Optional `fintel.get_short_volume` and `fintel.get_fails_to_deliver` provide distinct evidence, not substitutes for short interest.

For intraday context, follow the technical-analysis skill for Fintel MCP data such as sampled IEX bars. Keep IEX volume separate from consolidated daily volume, preserve adjustment differences and report lending measurements separately. Report the observed conditions and leave historical signal performance unassessed.

Lead with a provisional assessment, then positioning, counterevidence, catalysts, invalidation conditions and coverage. Keep settlement dates separate from quote timestamps. Borrow inventory is provider-specific, not total lending supply. Short-sale volume is not outstanding short interest; FTDs do not establish illegal activity or a forced-buy date. High short interest alone does not establish squeeze probability or timing.

Example: “Can ABC sustain a short squeeze?”

Read [evaluation cases](references/evaluation-cases.md) when validating this skill or preparing a release.

## Research operating contract

Define the requested security/universe, horizon and benchmark; state unspecified or not
applicable rather than inventing them. Validate observation dates, units, financial periods,
coverage and conflicting sources before combining evidence. Show formulas, input lineage and
explicit assumptions for calculations. Keep observations, inferred signals and scenarios separate.
Return a conclusion with contrary evidence, unresolved questions and what would change the
assessment. Save or monitor only when requested, through the existing authorization and
confirmation controls; a research request does not authorize persistent changes.

When using `fintel.get_last_price`, distinguish retained trades from `is_eod_fallback`. EOD
fallback has a closing date, not a trade timestamp; neither category proves live feed freshness.
Use `last_eod_close_date` for daily-close comparisons and `previous_close_date` for the daily-change
baseline. Preserve unknown session/freshness and missing range/volume; never combine a retained
older trade with newer daily bars as if they were one observation.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `short-squeeze-radar`, `securities-lending-monitor` if available. Follow the workflow's publication cadence, compare compatible dated observations, and surface coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
