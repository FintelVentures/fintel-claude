# Changelog

## 0.5.0

- Added shareable reports and worked examples for company briefings, short-squeeze assessments,
  watchlist briefings and earnings previews.
- Expanded options research and stock discovery. Added a workflow for alerts, private notebook
  entries, watchlist edits and team publishing.
- Updated tool references to Claude's display names and removed internal workflow labels.

## 0.4.3 and earlier

The 0.4.3 release added recurring research guidance and a dedicated skill. The original release
notes and reviewer examples remain in the repository history.

Screening instructions in 0.2.1 are synchronized with the OpenAI package 0.2.4. Deploy the matching API/common/jobs/web screening implementation, refresh the host catalog and verify authenticated execution; source/package validation does not establish a live-host pass.

Version 0.3.0 is synchronized with OpenAI 0.3.0. Fintel's release tooling verifies
skill and reference parity and packages a single plugin for directory review. Marketplace publication
and live-host evaluation are separate steps. Current source-mode changes require normal application deployment
and restart; installing portable instructions alone does not deploy server contracts.

### Macro data update (0.3.1)

The existing general research and valuation skills now discover and read the 120-series FRED
catalog through three general macro tools. Native units, rates, FX orientation, missing cells,
collection health and latest-retained revision limits remain explicit. This adds an observed
risk-free input without presenting it as WACC or a completed DCF. Both provider packages retain
28 skills and the existing ten R1 workflows. Refresh the MCP catalog and update the installed
plugin to load the new guidance; exported source alone does not update a cached host.

### API catalog alignment (0.3.2)

The 28 existing workflows now cover retained analyst revisions and US fiscal-target windows/rankings,
country market breadth and technical coverage, canonical sectors/classifications, explicit SEC
annual/quarterly/TTM statements and ratios, unmapped SEC facts, retained research-change feeds,
private saved thesis/evidence checks, Damodaran country risk inputs and explicit-assumption DCF.
General research links focused references for financial/price evidence, breadth/classifications and
private research. Specialist guidance preserves valuation-date peer FX, retained market-cap baseline
dates, earnings reconciliation and live-screen versus historical-receipt behavior. Missing or
withheld evidence stays unavailable; private research remains private and writes require exact
content approval. Billing recovery uses website links, with no billing MCP tools.

This is source guidance aligned with API contracts reviewed on 2026-11-19, not a live-host acceptance
result. Both provider manifests and the workflow release are 0.3.2; skill/reference files remain
byte-identical. Install the updated plugin and refresh the MCP catalog. Server changes require their
normal deployment/restart; a package update or Git push does not deploy tools, populate collectors
or publish a directory release. No connector URL, OAuth identity or account permission changes.
