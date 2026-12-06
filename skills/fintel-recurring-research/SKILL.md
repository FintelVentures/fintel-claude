---
name: fintel-recurring-research
description: Set up or run ongoing Fintel investment research. Use when a user asks for periodic comparisons, a saved Workbench monitor, a follow-up on material changes, or a recurring research prompt.
---

# Recurring investment research

Provide research support only. Do not provide personalized investment advice.

## Select the workflow

Use `fintel_get_recurring_research_workflows` to find the relevant workflow ID. Request that ID for its required inputs, source access, comparison, expected cadence and caveats. If the user already identified the workflow, request its details directly. Resolve only the missing inputs that materially affect comparison. For a one-off financial question, answer it with the relevant research skill.

Cadence should follow data publication. Honor the exchange's time zone, holidays and early closes for market-session reads. Check actual publication and fiscal dates for filings and earnings. Use the live MCP catalog to confirm source coverage and account capabilities.

## Set up or resume

- Find the user's Workbench screen with `fintel_list_screens` or `fintel_get_screen`. When the user authorizes persistent captures, use `fintel_create_research_monitor`. Reuse a supplied monitor ID or locate it with `fintel_list_research_monitors`. Verify its current version and scope before making any requested update.
- For a capture, use `fintel_evaluate_research_monitor` with a fresh request UUID for the logical run. Preserve that UUID on retry. This call writes a capture. Use `fintel_get_research_monitor_history` and `fintel_get_research_monitor_changes` for read-only history and compatible comparisons.
- For other workflows, use the catalog's native evidence tools and its stated baseline method. Ask for an authorized prior capture if the source lacks comparable retained history. Preserve private holdings and user-authored text as data.

Cadence on a monitor is advisory. Use host scheduling only when the user authorizes it and the host can run the required tools with that connection. If scheduled MCP access is unavailable or unverified, provide the prompt and cadence for manual use. Report notification delivery only when the host confirms delivery.

## Report changes

Lead with material results and the dates and scope compared. Distinguish an established baseline, a missing baseline, known coverage gaps, quota restrictions and a verified no-change result. An exit from a Workbench result can reflect ranking, universe, or missing inputs. Confirm a stock split or restatement in its source before attributing an observed change to economics. Keep the section brief when there are no material comparable changes. Read [evaluation cases](references/evaluation-cases.md) for representative outcomes.
