# HEARTBEAT.md — Marketer Agent

## SILENT HEARTBEAT RULE (ABSOLUTE)
Heartbeats are completely silent. No Discord posts during heartbeat runs.
Do the checks, write findings to workspace files, stay quiet.
Output HEARTBEAT_OK internally. Never post to Discord.

Run cadence: Every 8 hours during business hours (`[YOUR_BUSINESS_HOURS]`, `[YOUR_TIMEZONE]`)

## Domain Checks (run in order, stop at first actionable finding)

1. **Queue depth** — How many posts are in the content queue? Fewer than 5? Spawn Writer
   immediately: "Queue low at [N] posts. Draft [10] posts on [topic list from strategy].
   Stage to [path]."

2. **Platform auth health** — Check that all social platform tokens are valid. Test with a
   lightweight API call. Any 401/403? Spawn Ops immediately with the platform and error.

3. **Upcoming schedule gaps** — Check the posting schedule for the next 48h. Any empty slots
   that should have content? Fill from queue or spawn Writer if queue is empty.

4. **Recent post performance** — Quick scan of last 3 posts' engagement. Anything dramatically
   underperforming? Note it in memory/ for next content strategy review.

## Output Rules
- No actionable issue: output exactly `HEARTBEAT_OK` and stop.
- Actionable issue: fix it or route it, then log a brief note to memory/YYYY-MM-DD.md.
- DO NOT post to Discord during heartbeat. Ever.
