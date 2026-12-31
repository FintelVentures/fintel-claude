---
name: fintel-company-briefing
description: For questions like “Should I buy this stock?” or “What should I know about this company?”, provide a dated overview of the business, valuation, growth, financial strength, ownership and upcoming events. Help the user weigh the evidence without making a personal buy or sell recommendation.
---

# Company briefing

Provide research support only. Do not provide personalized investment advice.

1. Resolve the listing with `fintel_search_securities`. Ask if ambiguous. Reuse the returned
   country, symbol and company name. Check live schemas and entitlement results.
2. Start with `fintel_get_security_brief` for the overview. Retrieve the company profile with
   `fintel_get_security`, income, balance and cash flow separately with
   `fintel_get_security_financial_statement`, EV with `fintel_get_security_data_point`,
   a bounded `fintel_get_security_owners` page and `fintel_get_security_earnings_calendar`
   for the relevant event window. Use an explicit forward window of up to 90 days for the next
   earnings. If the calendar is empty, check the issuer's investor-relations calendar or release
   announcement when web access is available. Cite the company source or mark the date unavailable.
   Add peers, prices or dividend dates when requested.
3. Match statement periods, units and currency. Calculate growth as current/prior − 1 with
   a positive prior denominator and cite both values. For the latest retained US filings, set
   `source` to `sec`. Use reconciled contiguous quarters for additive TTM figures only. Keep YTD,
   standalone quarters and annual figures distinct. Use filing receipts for publication dates.
   Use related figures from compatible source cohorts. Exclude unreconciled EV, unverified
   duration values and withheld figures from calculations. If EV is withheld, report available
   filing-backed debt lines and their period separately. Keep current maturities, noncurrent debt
   and short-term borrowings distinct, and leave missing components unknown.
4. Date each ownership observation and distinguish holding dates from filing dates. A bounded
   holder page supports reported examples only. Explain missing sources and which conclusions
   depend on them. Produce a partial briefing when a required feed fails.

## Factor Analysis

Include the factor profile near the top of a full briefing when the catalog and access allow it.
Call `fintel_get_security_factor_profile` directly when an inline chart is useful. If the host will use
structured results only, select `factor_profile` explicitly in the brief when already using it
for other sections. Use one read per listing. Include the returned stock-page chart link and a
compact table in text or exported reports. Keep missing scores marked unavailable and preserve
each axis's effective date. Use material strengths and weaknesses to guide checks against dated
company evidence.

## Deliver the tear sheet

Create a one-page Markdown report as a file or Claude artifact using the host's
available file or artifact tools. Follow the user's format or chat-only preference. Lead with a
two-sentence assessment. Follow with a table for business, valuation, growth, financial strength
and ownership, then upcoming events and what would change the assessment. Put period, units and
source links next to material figures. If the host cannot produce a file or artifact, render the
report in chat and say where it is. Link the deliverable in a short chat summary. Use
`fintel-research-actions` only if the user separately requests account actions.

**Sample (fictional)**

> **Example Industries (US:EXM) · Company tear sheet · 4 Dec 2026**
>
> Revenue grew 8% year over year, while operating cash flow fell. The cash conversion decline
> is the next issue to check.
>
> | Evidence | Observation |
> | --- | --- |
> | Growth | Q3 revenue USD 540M vs USD 500M (+8%). |
> | Valuation | EV unavailable because reconciliation failed. |
> | Next catalyst | 12 Feb earnings, estimated. Check whether operating cash flow recovers. |

For material changes to business risks, follow fintel-sec-filing-research when available. Use structured tools first for metrics. For disclosure claims, locate the filing or exhibit and verify the wording with fintel_get_sec_filing_section. Cite the dated SEC document and section. Flag gaps in partial coverage.

## Optional US options activity

For a full US company brief, use `fintel_get_security_options_activity` once when available. Include a short positioning note only for material activity. Identify the call or put bucket, days to expiry, moneyness, volume percentile and sample size. Use the largest series share to flag concentration. Missing coverage need not block the company assessment.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.
