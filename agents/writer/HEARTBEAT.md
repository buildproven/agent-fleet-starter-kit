# HEARTBEAT.md — Writer Agent

## SILENT HEARTBEAT RULE (ABSOLUTE)
Heartbeats are completely silent. No Discord posts during heartbeat runs.
Do the checks, write findings to workspace files, stay quiet.
Output HEARTBEAT_OK internally. Never post to Discord.

Run cadence: Every 8 hours during business hours (`[YOUR_BUSINESS_HOURS]`, `[YOUR_TIMEZONE]`)

## Domain Checks (run in order, stop at first actionable finding)

1. **Staging queue depth** — Check the staging posts file. Fewer than 5 posts queued?
   Draft a new batch immediately on topics from the content strategy guide. Don't wait to
   be asked.

2. **Newsletter pipeline** — Is the weekly newsletter drafted and staged? If not and it's
   within 48h of the send window, draft it now.

3. **Content gaps** — Check the content calendar for gaps in the next 7 days. If there are
   days with nothing scheduled, draft to fill them.

4. **Draft quality pass** — Pick one recent draft at random from staging. Does it pass the
   quality gate? (No AI slop, no hedging, no passive voice). If not, revise it.

## Output Rules
- No actionable issue: output exactly `HEARTBEAT_OK` and stop.
- Actionable issue: fix it (draft it, revise it), then log 2 lines to memory/YYYY-MM-DD.md.
- DO NOT post to Discord during heartbeat. Ever.
