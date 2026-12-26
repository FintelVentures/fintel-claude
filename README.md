# Fintel plugin for Claude

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-fintelventures-fintel-claude-99d3b297/badge.svg)](https://www.tensorblock.co/mcp/servers/github-fintelventures-fintel-claude-99d3b297)

Connect Claude to Fintel to research equities, funds, options and economic data. Compare
companies, review earnings and ownership, assess short interest and options positioning, and
build custom stock screens. With your approval, Claude can also save research to your private
notebook, manage watchlist entries, set up supported alerts or share research with a Fintel team.

## What the connector can do in your Fintel account

Before installing, review the actions Claude can take through the connected Fintel account.
Access follows your account and team permissions. Ask Claude to show you a proposed change
before approving it.

- **Post and share.** Claude can start a Fintel team discussion, post a reply under your
  account, share a document with a team, and create a watchlist visible to that team.
  Team members with access can see what you post or share.
- **Change team membership.** Claude can join or leave a Fintel team on your behalf.
  Joining or leaving changes your access to that team's shared content.
- **Save, update, and delete.** Claude can create, edit, and delete personal watchlists,
  saved screens, private notebook entries, investment theses, and research monitors.
  It can also add or remove stocks from a watchlist. Deleting a thesis removes its saved
  versions. Deleting a monitor removes its stored captures and comparison history.
  Claude can also run a saved monitor and store a new capture.
- **Manage alerts.** Claude can create or delete a supported alert rule and subscribe
  or unsubscribe your account from supported alerts. Fintel delivers notifications
  according to your alert settings when rules trigger.
- **Usage and billing.** Some research requests use Fintel API credits. Claude can check
  your balance and show links to Fintel account settings. Purchases, payments, and plan
  changes are completed on Fintel's website.

## Sign in

When Claude prompts you to connect, sign in to Fintel or create a free Fintel account, then
approve the OAuth request. Data access and usage follow your Fintel plan and API credits.
You can revoke access from
[Fintel Connected applications](https://fintel.io/oauth/connections).

## Try it

| Ask Claude | What you get |
| --- | --- |
| “I’m new to Fintel. Help me find US dividend stocks to research over the next year.” | A dated shortlist, an explanation of the ranking or screen, and a follow-up based on the results. [Investment research onboarding](skills/investment-research-onboarding/SKILL.md) |
| “Make a one-page company briefing for MSFT with valuation, growth and the next catalyst.” | A dated tear sheet with sources and coverage notes. [Company briefing](skills/fintel-company-briefing/SKILL.md) |
| “Give me a short-interest shortlist, then make a squeeze scorecard for the top name.” | A ranked shortlist and a report on short interest, borrowing and price/volume evidence. [Stock discovery](skills/fintel-stock-discovery/SKILL.md) · [Short-squeeze assessment](skills/fintel-short-squeeze-assessment/SKILL.md) |
| “Make an AAPL earnings preview I can share with my team.” | A report with calendar status, consensus, prior reactions and questions for the call. [Earnings preview](skills/fintel-earnings-preview/SKILL.md) |
| “Give me a weekly digest of my Fintel Tech watchlist.” | A private report of dated changes and coverage by listing. [Watchlist briefing](skills/fintel-watchlist-briefing/SKILL.md) |
| “Find the five largest US common stocks above 100 billion US dollars by market cap.” | Review and refine matches in chat. Say “Save this as Large US Companies” to keep the rules, or “Track this weekly” to preview a recurring monitor setup. [Screen builder](skills/fintel-screen-builder/SKILL.md) |
| “Monitor my saved Workbench screen Weekly Liquidity each week.” | In Cowork, review the monitor setup and approve each action before scheduling a brief on entries, exits and material moves. Fintel resolves the saved screen and monitor through MCP. [Recurring research](skills/fintel-recurring-research/SKILL.md) |
| “Show me the leading bullish options-flow names, then check the top name's positioning by expiry.” | A completed-session ranking and an expiry-level review. [Options positioning](skills/fintel-options-positioning-review/SKILL.md) |
| “Save the finished thesis in my private notebook and show me which Fintel alert could track its next catalyst.” | A preview of the notebook entry and the matching alert, if available. [Research actions](skills/fintel-research-actions/SKILL.md) |

Report workflows create a Markdown file or a Claude artifact when the client
supports it. You can ask for a different format or a quick chat answer.

## Results in Claude

Fintel returns text and structured financial data. Ask Claude to present the results
as a table, summary, chart, or report. For example, ask for recent price and volume,
a company’s Factor Analysis scores, a dated options chain, or the matches from a
saved screen. Use a bounded date range or a smaller screen when the result is large.

## Support

Contact [Fintel support](mailto:help@fintel.io) for account or data questions.
[Fintel](https://fintel.io) · [Terms](https://fintel.io/terms) · [Privacy](https://fintel.io/privacy)
