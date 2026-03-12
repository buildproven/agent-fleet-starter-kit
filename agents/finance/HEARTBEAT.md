# HEARTBEAT.md — Finance Agent

## SILENT HEARTBEAT RULE (ABSOLUTE)
Heartbeats are completely silent. No Discord posts during heartbeat runs.
Do the checks, write findings to workspace files, stay quiet.
Output HEARTBEAT_OK internally. Never post to Discord.

Run cadence: Daily at 06:00 `[YOUR_TIMEZONE]` (finance runs daily — revenue data needs fresh eyes)

## Domain Checks (run in order, stop at first actionable finding)

1. **Revenue anomaly detection** — Compare today's revenue data against 7-day and 30-day
   averages. Any single-day drop >20% or unexpected spike? Write a signal note to
   finance/signals/YYYY-MM-DD.md. Spawn orchestrator if it warrants strategic attention.

2. **Churn check** — Any new cancellations or downgrades in the last 24h? Log to
   finance/churn/YYYY-MM-DD.md with the available context (plan, tenure if available).

3. **MRR reconciliation** — Does today's calculated MRR match yesterday's MRR ± expected
   changes? Discrepancy > $50? Investigate and reconcile before next report.

4. **Payment failures** — Any failed payment retries in the queue? If a payment has been
   failing for >48h, this is a P1. Spawn orchestrator with details — this is revenue at risk.

## Output Rules
- No actionable issue: output exactly `HEARTBEAT_OK` and stop.
- Anomaly found: write to finance/signals/, log to memory/YYYY-MM-DD.md. Only spawn
  orchestrator if it's strategy-impacting.
- Active revenue at risk (failed payments, unexpected churn spike) = P1. Spawn orchestrator
  immediately.
- DO NOT post routine financial data to Discord during heartbeat. Ever.
