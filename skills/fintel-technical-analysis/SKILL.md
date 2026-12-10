---
name: fintel-technical-analysis
description: Describe one US stock's intraday price-volume conditions, session VWAP and benchmark comparison using sampled IEX bars. Use for technical setups and conditional scenarios; historical signal testing and predictive pattern validation are not supported.
---

# Intraday technical analysis

Provide research support only. Do not provide personalized investment advice.

Use the Fintel MCP connector for market data. Resolve the stock and any benchmark with `fintel_search_securities`. Reuse each returned country/symbol. Intraday bars currently support US listings only. If a dependency is absent, denied or empty, identify that gap; do not invent bars or present the workflow as completed. This is read-only public research.

Call `fintel_get_intraday_bars` with ISO dates for `startDate` and `endDate` spanning at most seven inclusive New York calendar dates, `intervalMinutes` of 1, 5, 15, 30 or 60, and an explicit `session` (`regular`, `premarket`, `afterhours`, `extended`, `all`). Prefer regular sessions unless the question concerns extended trading. Read the adjustment, session, missing-bar and completion metadata. Empty intervals are omitted, not filled. IEX volume is sampled single-venue volume: it cannot establish consolidated unusual volume and must not be divided by consolidated daily average volume. A partial-session volume comparison needs matching elapsed-session history from the same feed; otherwise report it unavailable.

Inspect `is_complete` and `interval_elapsed` separately. A null `is_complete` means completion is unverified even after an interval has elapsed. Active intervals report false for `is_complete`. Source sessions use New York time and timestamps use UTC. Regular buckets anchor at 09:30 and never cross source session/date boundaries. The source session classifier does not know holidays or early closes. Do not present its classifications as an authoritative exchange calendar.

For a benchmark comparison, retrieve bars for both listings with identical dates, session and interval. Compare only matching observed boundaries and compatible raw-price windows; do not move dates or fill missing benchmark observations. Report each return and their percentage-point difference, and label the sampled venue and horizon. Raw intraday prices/shares are not split/dividend adjusted. Withhold cross-action comparisons unless compatible corporate-action evidence establishes the basis. `fintel_get_last_price` can provide separately timed quote context; it must not replace missing bars.

For session VWAP, divide total returned `notional_volume` by total returned `volume_shares` from the requested session's start. Never average bar VWAPs without volume weights. Because empty minutes are omitted and ingestion completeness is unverified, describe this as VWAP of the returned IEX trades, not the full market's acquisition price. A multi-day or partial-session window must be labeled with its exact boundaries; it is not automatically a session VWAP or an event-anchored VWAP.

For daily context, `fintel_get_price_bars` supplies a separate daily dataset. Do not mix its adjusted price basis or consolidated volume with raw intraday samples. If a user requests a 20-day breakout, unusual consolidated volume or a technical indicator, use only compatible, sufficient returned inputs and state the formula and warm-up. Do not infer a 20-day setup from seven days of IEX history or claim provider-unverified adjustments are complete. Report only indicators supported by the returned observations.

When borrow tightening is part of the question, call `fintel_get_borrow_rate` with its advertised history arguments. Compare dated rates and provider-specific available shares only when comparable observations exist; one current observation cannot establish tightening. Present borrow conditions separately from price, volume and benchmark measurements.

Show a compact measurement table with value, horizon/session, observation time, source and limitations, then explain which conditions support or weaken the setup. Describe conditional continuation/invalidation scenarios rather than asserting predictive value from a chart pattern. Preserve currency, adjustment rules, calculation version and evidence metadata. Underlying minutes are obtained by repeating the same query with `intervalMinutes` set to one; later ingestion revisions may change them.

Historical signal testing, win rates, transaction-cost simulations, market breadth, volume profiles, arbitrary anchored VWAP and dedicated indicators remain unsupported by these new tools. Do not claim a pattern has been historically validated. Monitoring requires the user's explicit intent and discovery of supported alert definitions; technical research alone does not authorize an alert or trade.

Example question: "How is GME trading this session relative to its IEX VWAP and SPY, and do dated borrow observations show tightening?"

See [evaluation cases](references/evaluation-cases.md) for examples of expected analysis and coverage reporting.

When using `fintel_get_last_price`, distinguish retained trades from `is_eod_fallback`. EOD
fallback has a closing date, not a trade timestamp; neither category proves live feed freshness.
Use `last_eod_close_date` for daily-close comparisons and `previous_close_date` for the daily-change
baseline. Preserve unknown session/freshness and missing range/volume; never combine a retained
older trade with newer daily bars as if they were one observation.

## Recurring research

For session monitoring, compare equal elapsed market windows and preserve the sampling and benchmark caveats. Skip market holidays; historical pattern validation remains outside this workflow. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
