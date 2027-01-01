# Fintel plugin for Claude

The Fintel plugin for Claude is for beginners and experienced investors.

Use Fintel in Claude to screen stocks, compare companies and review financial statements,
earnings, dividends and valuation. See how analysts rate a stock, compare their price
targets and check how their earnings and revenue estimates have changed.

See insider trade disclosures, institutional holdings reported on Form 13F, and
ETF holdings from regulatory filings. Review U.S. end-of-day options volume, open
interest, implied volatility, put/call ratios and modeled gamma exposure. Follow watchlist
changes, upcoming company events, market breadth and economic data, or check short interest
and squeeze risk.

With your approval, Claude can also save research to your private
notebook, manage watchlist entries, set up supported alerts or share research with a Fintel team.

Search indexed SEC filings and exhibits across companies, compare disclosures and cite original SEC documents. Coverage is partial. Try “Compare the risk factors in Apple’s two latest available 10-Ks and cite both reports.”

## Try it

| Ask Claude | What you get |
| --- | --- |
| “I'm new to investing. Help me find US dividend stocks to research over the next year.” | A dated shortlist, an explanation of the ranking or screen, and a follow-up based on the results. [Investment research onboarding](skills/investment-research-onboarding/SKILL.md) |
| “Make a one-page company briefing for MSFT with valuation, growth and the next catalyst.” | A dated tear sheet with sources and coverage notes. [Company briefing](skills/fintel-company-briefing/SKILL.md) |
| “What do analysts expect for MSFT? Compare ratings, price targets and changes to next fiscal year’s earnings estimates.” | A dated view of consensus, where analysts disagree, and any gaps in the estimate history. [Analyst expectations](skills/fintel-analyst-expectations-review/SKILL.md) |
| “Review options positioning for NVDA: put/call volume, open interest changes and implied volatility by expiry.” | A dated, end-of-day review with coverage notes. [Options positioning](skills/fintel-options-positioning-review/SKILL.md) |
| “What does VTI hold, and how concentrated is it?” | Top disclosed holdings and allocations with the reporting date and coverage limits. [Fund holdings](skills/fintel-fund-holdings-review/SKILL.md) |
| “Make an AAPL earnings preview I can share with my team.” | A report with calendar status, consensus, prior reactions and questions for the call. [Earnings preview](skills/fintel-earnings-preview/SKILL.md) |
| “Give me a weekly digest of my Fintel Tech watchlist.” | A private report of dated changes and coverage by listing. [Watchlist briefing](skills/fintel-watchlist-briefing/SKILL.md) |
| “Find the five largest US common stocks above 100 billion US dollars by market cap.” | Review and refine matches in chat. Say “Save this as Large US Companies” to keep the rules, or “Track this weekly” to preview a recurring monitor setup. [Screen builder](skills/fintel-screen-builder/SKILL.md) |
| “Monitor my saved Workbench screen Weekly Liquidity each week.” | In Cowork, review the monitor setup and approve each action before scheduling a brief on entries, exits and material moves. Fintel resolves the saved screen and monitor through MCP. [Recurring research](skills/fintel-recurring-research/SKILL.md) |
| “Save the finished thesis in my private notebook and show me which Fintel alert could track its next catalyst.” | A preview of the notebook entry and the matching alert, if available. [Research actions](skills/fintel-research-actions/SKILL.md) |
| “Give me a short-interest shortlist, then make a squeeze scorecard for the top name.” | A ranked shortlist and a report on short interest, borrowing and price/volume evidence. [Stock discovery](skills/fintel-stock-discovery/SKILL.md) · [Short-squeeze assessment](skills/fintel-short-squeeze-assessment/SKILL.md) |

Report workflows create a Markdown file or a Claude artifact when the client
supports it. You can ask for a different format or a quick chat answer.

## Sign in

When Claude prompts you to connect, sign in to Fintel or create a free Fintel account, then
approve the OAuth request. Data access and usage follow your Fintel plan and API credits.
You can revoke access from
[Fintel Connected applications](https://fintel.io/oauth/connections).

## What the connector can do in your Fintel account

Access follows your account and team permissions. Review proposed changes before approving them.

Claude can create, rename or edit watchlists, add or remove stocks, and permanently delete lists and their items. Edits to shared lists can appear in team activity. Listing watchlists or loading account context can initialize a missing Follow List from existing follows.

Claude can save, replace or delete private notebook entries and create, revise or permanently delete private investment theses and their versions and evidence. It can save, update or permanently delete a screen, including its strategy results, performance history, backtests, linked monitors and captures. It can create or update private monitors, run them to store captures and comparisons, or delete them and their history.

Claude can create private alert rules, subscribe or unsubscribe, and delete rules. Deleting a custom alert definition also deletes its subscription and delivered messages. Fintel sends notifications according to alert settings.

Claude can join public teams or leave teams, changing your access and posting membership activity. It can publish team watchlists, documents, topics and replies. Documents, topics and replies can send notifications to eligible members.

Claude can save public short-interest or float figures, dates, source URLs and excerpts to Fintel's shared research database. Authorized Fintel researchers can retrieve these unverified observations. When enabled, the Market Radar widget sends interaction events to Fintel's usage log.

Some requests consume API credits. The connector makes no purchases, moves no money, places no trades and changes no plans.

### Tools that change data, send information or change access

Ordinary request logging and API credit accounting apply across the catalog. The Market Radar event is listed because logging the interaction is its explicit action.

| Tool | What it changes or sends | Who can see the result | Can it be reversed? |
| --- | --- | --- | --- |
| `fintel.get_account_context` | Reads account context and may create a missing Follow List and populate it from existing follows. | Account owner. | Items can be edited. The default list cannot be deleted through the connector. |
| `fintel.list_stock_lists` | Lists personal watchlists and may initialize the same Follow List. | Account owner. | Items can be edited. The default list cannot be deleted through the connector. |
| `fintel.record_short_position_observations` | Saves sourced short-interest or float figures, dates, source URLs and excerpts as unverified evidence in Fintel's shared research database. | Fintel users with access to the observations tool. | The connector offers no withdrawal. |
| `fintel.create_stock_list` | Creates a personal watchlist and optional initial items. | Account owner. | The owner can delete it. |
| `fintel.update_stock_list` | Replaces a watchlist name and updates the description if provided. Activity is recorded for shared lists. | Account owner or authorized team members. | Prior values can be entered again. Activity remains. |
| `fintel.patch_stock_list` | Updates supplied watchlist fields (name or description). Activity is recorded for shared lists. | Account owner or authorized team members. | Prior values can be entered again. Activity remains. |
| `fintel.delete_stock_list` | Permanently deletes a watchlist and its items. Records team activity for shared lists. | Account owner or authorized team members. | No. A recreated list has a new identity. |
| `fintel.add_stock_list_item` | Adds a listing to an authorized watchlist and records team activity when shared. | Account owner or authorized team members. | The item can be removed. Activity remains. |
| `fintel.delete_stock_list_item` | Deletes a watchlist item and its saved details, can unfollow a security, and records team activity when shared. | Account owner or authorized team members. | The listing can be added again. Its old item and activity are not restored. |
| `fintel.create_notebook_document` | Saves a private notebook entry. | Account owner. | The owner can delete it. |
| `fintel.update_notebook_document` | Replaces a private entry's title and content. | Account owner. | Prior content can be restored from a separate copy. |
| `fintel.delete_notebook_document` | Permanently deletes a private notebook entry. | Account owner. | No. |
| `fintel.create_alert_definition` | Creates a private custom alert and optionally enables a subscription that can deliver notifications. Dry run previews only. | Account owner and their configured notification destinations. | The owner can unsubscribe or delete it. Delivered notifications cannot be recalled. |
| `fintel.delete_alert_definition` | Permanently deletes an owned custom alert definition, its subscription and its delivered message records. | Account owner. | No. |
| `fintel.create_alert_subscription` | Creates or reactivates a subscription to an available alert, allowing Fintel to deliver notifications. | Account owner and their configured notification destinations. | The owner can unsubscribe. Delivered notifications cannot be recalled. |
| `fintel.update_alert_subscription` | Enables or disables an existing subscription and future notifications. | Account owner and their configured notification destinations. | The owner can change the status back. Delivered notifications cannot be recalled. |
| `fintel.delete_alert` | Permanently deletes an owned alert rule. | Account owner. | No. A rule can be recreated separately. |
| `fintel.join_team` | Joins a public team, grants member access and posts a join entry in team activity. | Account owner and people who can see team membership or activity. | The member can leave. The activity remains. |
| `fintel.leave_team` | Deletes membership, removes membership-based access and posts a departure in team activity. | Account owner and people who can see team membership or activity. | Eligible public teams can be rejoined. Restricted access requires team approval. The activity remains. |
| `fintel.add_team_stock_list` | Publishes a team-owned watchlist and optional initial items. | People with access to the team's watchlists. | A user with write access can delete the list. |
| `fintel.add_team_document` | Publishes a document to the team notebook and sends notifications to eligible recipients. | People with notebook access and eligible notification recipients. | The connector offers no team document undo. Sent notifications cannot be recalled. |
| `fintel.add_team_topic` | Posts a discussion under the user's name and can notify mentioned users and eligible team recipients. | People with discussion access, subject to moderation, and eligible notification recipients. | The connector offers no topic undo. Sent notifications cannot be recalled. |
| `fintel.create_team_topic_comment` | Posts a reply under the user's name and can notify mentioned users and eligible team recipients. | People with discussion access, subject to moderation, and eligible notification recipients. | The connector offers no reply undo. Sent notifications cannot be recalled. |
| `fintel.create_screen` | Saves a private Workbench screen definition. | Account owner. | The owner can delete it. |
| `fintel.update_screen` | Replaces the name and rules of a private screen and optionally changes its summary. | Account owner. | Prior values can be entered again. |
| `fintel.delete_screen` | Permanently deletes an owned screen, strategy results, performance history, backtests, linked monitors and captures. Dry run previews only. | Account owner. | No. |
| `fintel.create_research_thesis` | Saves a private thesis and its first immutable version. | Account owner. | The owner can delete the thesis and all versions. |
| `fintel.revise_research_thesis` | Appends an immutable snapshot and makes it current. Prior snapshots are preserved. | Account owner. | Prior content can be saved as a new version. Existing versions remain. |
| `fintel.delete_research_thesis` | Permanently deletes the thesis, all versions and evidence. Minimal retry fingerprints remain. | Account owner. | No. |
| `fintel.create_research_monitor` | Saves a private monitor tied to an owned screen. | Account owner. | The owner can delete it. |
| `fintel.update_research_monitor` | Saves revised monitor settings, changes the current version and starts a new comparison baseline. | Account owner. | Prior settings can be saved as a new version. |
| `fintel.delete_research_monitor` | Permanently deletes a private monitor, versions, captures and comparison history. Dry run previews only. | Account owner. | No. |
| `fintel.evaluate_research_monitor` | Runs a saved screen and stores a private capture and comparison. | Account owner. | The connector offers no individual capture deletion. Deleting the monitor removes its history. |
| `fintel.market_radar_event` | Sends a fixed widget interaction event to Fintel's usage log when the widget is enabled. | Fintel operators with access to usage logs. | The connector offers no deletion. |

## Results in Claude

Fintel returns text and structured financial data. Ask Claude to present the results
as a table, summary, chart, or report. For example, ask for recent price and volume,
a company’s Factor Analysis scores or the matches from a
saved screen. Use a bounded date range or a smaller screen when the result is large.

## Support

Contact [Fintel support](mailto:help@fintel.io) for account or data questions.
[Fintel](https://fintel.io) · [Terms](https://fintel.io/terms) · [Privacy](https://fintel.io/privacy)
