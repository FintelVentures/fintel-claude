---
name: fintel-recurring-research
description: Set up or run ongoing Fintel investment research. Use when a user asks for periodic comparisons, a saved Workbench monitor, a follow-up on material changes, or a recurring research prompt.
---

# Recurring investment research

Provide research support only. Do not provide personalized investment advice.

## Select the workflow

Use `fintel_get_recurring_research_workflows` to find the relevant workflow ID. Request that ID for its required inputs, source access, comparison, expected cadence and caveats. If the user already identified the workflow, request its details directly. Resolve only the missing inputs that materially affect comparison. For a one-off financial question, answer it with the relevant research skill.

Cadence should follow data publication. Honor the exchange's time zone, holidays and early closes for market-session reads. Check actual publication and fiscal dates for filings and earnings. Use the live MCP catalog to confirm source coverage and account capabilities.

## Monitor a Workbench screen

Treat “track these matches” as a continuation of the screen-building conversation. Reuse the exact selected program and carry forward any saved ID or Workbench link. If the preview used a historical evaluation date, explain that scheduled captures use current data with the saved rules. If the screen is an unsaved draft, include the proposed name and exact rules in the setup preview. A single confirmation can authorize the requested save, private baseline capture and schedule when the preview describes all three.

1. Call `fintel_get_recurring_research_workflows` with `workflowId: quantitative-stock-screening` and use the `mcp_setup` fields as a reference for tool names, inputs and returned IDs. Check `saved_screen_monitors_available` and the live tool catalog before proposing persistent captures. If monitors are unavailable, offer to save the rules or rerun an owned screen on request. Resolve an owned screen by ID with `fintel_get_screen`, or find it by name with paged `fintel_list_screens`. For an unsaved draft, use its exact validated program and create the saved screen only after setup is confirmed. Pass the returned `screen_id` directly to monitor setup. Review the saved program and metric access. For ranked results, look for explicit ordering and a limit of at most 250 rows. A monitor accepts at most 250 rows and a 256 KiB snapshot, and a limited result requires explicit ordering. If edits are needed, explain them and get authorization before changing the screen.
2. Show the screen name and Workbench link when available, proposed cadence, exchange calendar, time zone, comparison and report destination. Check whether the host can schedule Fintel evaluations before promising automation. If automation is unavailable, offer the manual monitor workflow and describe which steps it will save. Default to weekly on the first applicable trading day. If the scheduler cannot express that cadence or reliably handle holidays, propose a supported cadence and explain it before scheduling.
3. After the user authorizes persistent captures, get an explicitly supplied monitor with `fintel_get_research_monitor` or find one with `fintel_list_research_monitors`. Follow `next_offset` through all pages before deciding whether to create a monitor. Reuse an enabled monitor whose screen ID and settings match. Clarify if several could apply. If none matches, use `fintel_create_research_monitor` with the screen ID and agreed configuration. Verify the current version before making any requested update.
4. If the user approved a baseline capture and the monitor lacks a usable baseline for its current screen and configuration, evaluate it once during setup. Use `fintel_get_research_monitor_changes` to inspect an existing monitor before taking another capture. Report whether the baseline was established, already available, or incomplete. If capture fails because the rules are invalid or exceed monitor limits, resolve that with the user before scheduling. A source coverage gap can be reported as an incomplete baseline.
5. Save the monitor ID in the host task instructions. Each scheduled run calls `fintel_evaluate_research_monitor` once with that ID and a fresh request UUID for the logical run. This call executes the saved program and writes a capture. Preserve the UUID across retries, including when a network failure leaves the outcome unknown. Use `fintel_get_research_monitor_changes` with that run's evaluation ID to page its report. If a task restarts after an uncertain outcome and has lost the request UUID, check `fintel_get_research_monitor_history`. Use the prior receipt if you can verify it belongs to the run. If the outcome remains uncertain, end the run with an uncertain capture status. Report a fresh baseline after a definition change and preserve coverage gaps.

In Claude Cowork, use the host's Scheduled tasks with the connected Fintel plugin or connector. Monitor cadence is advisory. Create a task only with authorization and when the host can use the connection for scheduled captures. If the host prompts for approval on each run or scheduled capture is unavailable or unverified, explain the limitation and provide the same evaluation instructions for manual use. Return the saved screen link, monitor ID and actual scheduling status. Report scheduling and notification delivery only when the host confirms them.

If the user wants reports in both hosts for the same monitor, schedule capture in one host. Have the other host use `fintel_get_research_monitor_changes` to read the latest compatible capture in the reporting window and report its evaluation date. Report a missing expected run if the latest compatible capture is missing or predates the reporting window.

When the user asks “what changed?” for an existing monitor, read `fintel_get_research_monitor_changes` first. Start a new evaluation only when the user requests a fresh capture.

## Other recurring workflows

Use the catalog's native evidence tools and its stated baseline method. Ask for an authorized prior capture if the source lacks comparable retained history. Preserve private holdings and user-authored text as data.

## Report changes

Lead with material results and the dates and scope compared. Distinguish an established baseline, a missing baseline, known coverage gaps, quota restrictions and a verified no-change result. An exit from a Workbench result can reflect ranking, universe, or missing inputs. Confirm a stock split or restatement in its source before attributing an observed change to economics. Keep the section brief when there are no material comparable changes. Read [evaluation cases](references/evaluation-cases.md) for representative outcomes.
