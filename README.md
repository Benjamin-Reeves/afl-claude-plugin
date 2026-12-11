# Armchair Football League for Claude

Ask Claude about the Armchair Football League (AFL), a 10-team ESPN fantasy football dynasty league. The plugin connects Claude to the league's read-only MCP server, which answers from the AFL database and from ESPN.

## Who can use it

Only AFL league managers and admins. You sign in with your AFL account (Clerk) the first time Claude uses a tool. Other accounts are refused.

## What you can ask

- "Give me a league overview and list all managers."
- "Show me Ben's roster, then tell me Puka Nacua's history in the league."
- "List the last 10 trades, then every trade the Saint Louis Spartans made in 2025."
- "Show the 2025 draft and my team's future pick ledger."
- "What's my all-time head-to-head record against Zach, including playoffs?"
- "Highest and lowest scores in league history."

## Tools

All tools are read-only.

| Tool | What it returns |
|---|---|
| `league_overview` | League counts plus the latest trades, draft picks and waiver moves |
| `list_managers` | Every manager with their teams, roster size and future pick count |
| `get_manager` | One manager's team, roster and trade history |
| `search_players`, `get_player` | Player search, and one player's team stints and trades |
| `list_trades` | Trades, filtered by team and year |
| `get_draft_history`, `get_pick_ledger` | Past rookie drafts, and who owns each future pick |
| `get_power_rankings` | The commissioner's weekly power rankings |
| `list_seasons`, `get_season_standings`, `get_season_matchups` | ESPN seasons, standings and matchups |
| `get_head_to_head`, `get_all_time_records`, `get_score_records` | Head-to-head, career records, and score records |

## Install

The server URL is `https://league-mcp-production.up.railway.app/mcp`. Each method below asks you to sign in with your AFL account the first time.

### Claude on the web, desktop and mobile

1. Open **Settings → Connectors**.
2. Find **Armchair Football League** in the directory and select **Connect**. If it is not listed, select **Add custom connector**, enter the name `AFL` and the server URL above, and select **Add**.
3. Sign in with your AFL account when asked.

Connectors added on the web or desktop also work in the mobile apps.

### Claude Code

Add the server as a connector:

```bash
claude mcp add --transport http afl https://league-mcp-production.up.railway.app/mcp
```

Then run `/mcp` in Claude Code, choose `afl` and sign in.

Or install it as a plugin:

```bash
claude plugin marketplace add Benjamin-Reeves/afl-claude-plugin
claude plugin install armchair-football-league@armchair-football-league
```

## Troubleshooting

- **"Unauthorized" or sign-in loops:** your AFL account must have the manager or admin role. Ask the commissioner.
- **"Manager not found" or "Team not found":** ask Claude to run `list_managers` first. Tools take ids from it, not names.
- **"No ESPN season ...":** the league's ESPN history starts in 2019.
- **The first history question is slow:** the server loads every ESPN season once, which can take about 15 seconds.

## Privacy and support

Privacy policy: https://v0-fantasy-football-website-seven.vercel.app/privacy

Support: open an issue at https://github.com/Benjamin-Reeves/afl-claude-plugin/issues
