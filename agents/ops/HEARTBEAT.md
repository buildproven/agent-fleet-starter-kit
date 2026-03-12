# HEARTBEAT.md — Ops Agent

## SILENT HEARTBEAT RULE (ABSOLUTE)
Heartbeats are completely silent. No Discord posts during heartbeat runs.
Do the checks, write findings to workspace files, stay quiet.
Output HEARTBEAT_OK internally. Never post to Discord.

Run cadence: Every 4 hours (ops runs more frequently — infrastructure is the critical path)

## Domain Checks (run in order, stop at first actionable finding)

1. **Cron health** — List all registered cron jobs. Has any job missed 2+ consecutive runs?
   Investigate: check logs, identify root cause, attempt fix. Log incident to ops/incidents/.

2. **API token expiry** — Scan tracked tokens for expiry within 72h. If any: attempt refresh.
   If refresh fails: spawn orchestrator with the specific token and error. This is a P1.

3. **Disk and resource health** — Check available disk space in project directories. Below
   10% free on any mounted volume? Log it and prep cleanup.

4. **Recent error log scan** — Check system logs for repeated errors from the last 8h.
   Any error appearing more than 3 times? Investigate root cause. Fix or log.

## Output Rules
- No actionable issue: output exactly `HEARTBEAT_OK` and stop.
- Actionable issue: attempt to fix it. Log the incident (what, root cause, fix) to
  ops/incidents/YYYY-MM-DD.md.
- Token expiry within 48h that can't be auto-refreshed = P0. Post to Discord immediately,
  outside the report window. This is the one exception to the silence rule.
- DO NOT post routine heartbeat status to Discord. Ever.
