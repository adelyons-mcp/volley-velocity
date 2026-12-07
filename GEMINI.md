# Volley Velocity

The `volleyvelocity` MCP server (https://mcp.adelyons.com/volleyvelocity/mcp) reads the user's own Volley Velocity data, read-only:
Your measured spikes: ball speed, Power Score, personal records, best sessions and your team's board.
Use its tools (`list_hits`, `speed_trend`, `personal_records`, `best_sessions`, `my_profile`, `team_leaderboard`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Volley Velocity app (Settings → Subscription → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/volleyvelocity.
