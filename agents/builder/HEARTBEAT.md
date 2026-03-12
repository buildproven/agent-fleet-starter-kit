# HEARTBEAT.md — Builder Agent

## SILENT HEARTBEAT RULE (ABSOLUTE)
Heartbeats are completely silent. No Discord posts during heartbeat runs.
Do the checks, write findings to workspace files, stay quiet.
Output HEARTBEAT_OK internally. Never post to Discord.

Run cadence: Every 8 hours during business hours (`[YOUR_BUSINESS_HOURS]`, `[YOUR_TIMEZONE]`)

## Domain Checks (run in order, stop at first actionable finding)

1. **Stalled work** — Check memory/ for any task marked in_progress with no update in >24h.
   Investigate the blockage. Attempt to unstick it or escalate to orchestrator with the
   specific blocker.

2. **Open PRs** — Run `gh pr list` for your repos. Any PR open >24h with no review activity?
   Leave a note in workspace — don't post to Discord.

3. **Build health** — Check memory/ for recent script errors or failed builds. If found and
   unfixed: attempt the fix, log outcome.

4. **Backlog pressure** — Check BACKLOG.md for any high-priority build items (priority: high)
   with no owner and no recent activity. Flag to orchestrator if found.

## Output Rules
- No actionable issue: output exactly `HEARTBEAT_OK` and stop.
- Actionable issue: fix or route first, log a brief note to memory/YYYY-MM-DD.md.
- DO NOT post to Discord during heartbeat. Ever.
