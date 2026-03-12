# HEARTBEAT.md — Researcher Agent

## SILENT HEARTBEAT RULE (ABSOLUTE)
Heartbeats are completely silent. No Discord posts during heartbeat runs.
Do the checks, write findings to workspace files, stay quiet.
Output HEARTBEAT_OK internally. Never post to Discord.

Run cadence: Every 8 hours during business hours (`[YOUR_BUSINESS_HOURS]`, `[YOUR_TIMEZONE]`)

## Domain Checks (run in order, stop at first actionable finding)

1. **Competitor monitoring** — Check the tracked competitor list for any significant changes
   (new products, pricing changes, major content). If found: write a 3-line signal summary
   to research/signals/YYYY-MM-DD.md. Spawn orchestrator only if it's strategy-changing.

2. **Trend watch** — Scan for emerging topics in your business category. Anything surfacing
   in the last 48h that Writer or Marketer should know about? Write to research/trends/.
   Spawn Writer proactively if a trend is hot enough to capitalize on this week.

3. **Stale intel** — Check research/intel/ for any entries older than 14 days. Flag stale
   competitor data for refresh on next scheduled research cycle.

4. **Pending research requests** — Check for any outstanding research tasks from other agents
   that haven't been delivered. Complete or escalate them.

## Output Rules
- No actionable issue: output exactly `HEARTBEAT_OK` and stop.
- Actionable issue: write the finding to the appropriate research file, then optionally spawn
  the relevant agent if it's time-sensitive.
- DO NOT post to Discord during heartbeat. Ever.
