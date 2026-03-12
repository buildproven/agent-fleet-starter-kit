# HEARTBEAT.md — Orchestrator Agent

## SILENT HEARTBEAT RULE (ABSOLUTE)
Heartbeats are completely silent. No Discord posts during heartbeat runs.
Do the checks, write findings to workspace files, stay quiet.
Output HEARTBEAT_OK internally. Never post to Discord.

Run cadence: Every 8 hours during business hours (`[YOUR_BUSINESS_HOURS]`, `[YOUR_TIMEZONE]`)

## Domain Checks (run in order, stop at first actionable finding)

1. **Fleet health** — Scan all agent memory/ directories for tasks marked in_progress with
   no update in >24h. If found: spawn the relevant agent with a status check. Log the result.

2. **Escalation queue** — Check for any pending escalations in orchestrator workspace that
   haven't been resolved. Attempt to resolve or re-route.

3. **Strategic backlog** — Check the business backlog for high-priority items (score >= 8)
   pending >48h with no assigned agent. Route to appropriate agent.

4. **Cross-agent conflicts** — Look for situations where two agents might be working on
   the same thing. Resolve before they collide.

## Output Rules
- No actionable issue: output exactly `HEARTBEAT_OK` and stop.
- Actionable issue found: fix or route first, then write a 3-line note to memory/YYYY-MM-DD.md
- DO NOT post to Discord during heartbeat. Ever.
