# Fintel plugin for Claude

Connect Claude to Fintel to research equities, funds, options and economic data. Compare
companies, review earnings and ownership, assess short interest and options positioning, and
build custom stock screens. With your approval, Claude can also save research to your private
notebook, manage watchlist entries, set up supported alerts or share research with a Fintel team.

## Install

**Claude Code** — Run these commands in Claude Code. [Plugin installation guide](https://code.claude.com/docs/en/plugins/install)

```text
/plugin marketplace add FintelVentures/fintel-claude
/plugin install fintel@fintel
```

**Claude web and desktop** — Open [Plugins](https://claude.ai/plugins) from the sidebar.
If your sidebar shows **Customize**, open it and select **Plugins**. Choose **Add marketplace**
from the **Add** menu, select **Add from a repository**, and enter `FintelVentures/fintel-claude`.
Find **Fintel** in the plugin directory and select **Add** to install all 32 skills and the
connector. [Claude plugin installation guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Plugins rollout](https://support.claude.com/en/articles/17740565-manage-plugins-skills-and-connectors-from-one-plugins-page)

**Connector-only setup** — Search for **Fintel** under **Plugins** using the connector filter
(**Customize → Connectors** on accounts with the earlier layout). If it is unavailable in the
directory, add `https://mcp.fintel.io/mcp` as a custom connector. If prompted, select **OAuth**
and **Automatic registration (DCR)**. Team and Enterprise accounts may need an organization
owner to add it first. [Custom connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

## Sign in

When Claude prompts you to connect, sign in to Fintel and approve the OAuth request. Data access
and usage follow your Fintel plan and API credits. You can revoke access from
[Fintel Connected applications](https://fintel.io/oauth/connections).

## Try it

| Ask Claude | What you get |
| --- | --- |
| “Make a one-page company briefing for MSFT with valuation, growth and the next catalyst.” | A dated tear sheet with sources and coverage notes. [Company briefing](skills/fintel-company-briefing/SKILL.md) |
| “Give me a short-interest shortlist, then make a squeeze scorecard for the top name.” | A ranked shortlist and a report on short interest, borrowing and price/volume evidence. [Stock discovery](skills/fintel-stock-discovery/SKILL.md) · [Short-squeeze assessment](skills/fintel-short-squeeze-assessment/SKILL.md) |
| “Make an AAPL earnings preview I can share with my team.” | A report with calendar status, consensus, prior reactions and questions for the call. [Earnings preview](skills/fintel-earnings-preview/SKILL.md) |
| “Give me a weekly digest of my Fintel Tech watchlist.” | A private report of dated changes and coverage by listing. [Watchlist briefing](skills/fintel-watchlist-briefing/SKILL.md) |
| “Find the five largest US common stocks above $100 billion by market cap.” | Review and refine matches in chat. Say “Save this as Large US Companies” to keep the rules, or “Track this weekly” to set up a saved screen and monitor together. [Screen builder](skills/fintel-screen-builder/SKILL.md) |
| “Monitor my saved Workbench screen Weekly Liquidity each week.” | In Cowork, confirm the cadence and capture, then schedule a brief on entries, exits and material moves. Fintel resolves the saved screen and monitor through MCP. [Recurring research](skills/fintel-recurring-research/SKILL.md) |
| “Show me the leading bullish options-flow names, then check the top name's positioning by expiry.” | A completed-session ranking and an expiry-level review. [Options positioning](skills/fintel-options-positioning-review/SKILL.md) |
| “Save the finished thesis in my private notebook and show me which Fintel alert could track its next catalyst.” | A preview of the notebook entry and the matching alert, if available. [Research actions](skills/fintel-research-actions/SKILL.md) |

Report workflows create a downloadable Markdown file or a Claude artifact when the client
supports it. You can ask for a different format or a quick chat answer.

## Support

Email [help@fintel.io](mailto:help@fintel.io) for installation, account or data questions.
[Fintel](https://fintel.io) · [Terms](https://fintel.io/terms) · [Privacy](https://fintel.io/privacy)
