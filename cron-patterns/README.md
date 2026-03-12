# Cron Patterns

OpenClaw cron job templates for autonomous fleet operation.

## How to Use

1. Copy the JSON template you need
2. Replace all `[PLACEHOLDER]` values with your actual config
3. Import into OpenClaw:
   ```bash
   openclaw cron create --file cron-patterns/daily-heartbeat.json
   ```
4. Verify it registered:
   ```bash
   openclaw cron list
   ```
5. Test with a manual trigger before enabling:
   ```bash
   openclaw cron trigger [cron-id]
   ```

## Templates

| File | Purpose | Recommended Frequency |
|------|---------|-----------------------|
| `daily-heartbeat.json` | Keep agents alive and self-monitoring | Every 8h during business hours |
| `weekly-reporting.json` | Aggregate fleet performance summary | Weekly, in report window |
| `content-pipeline.json` | Automated content drafting and queuing | Daily (Writer), 3x/week (Marketer) |
| `health-checks.json` | Infrastructure and token health | Every 4h (Ops) |

## Start Here

Deploy in this order:
1. `health-checks.json` -- Ops agent, ensures infrastructure is healthy
2. `daily-heartbeat.json` -- All agents, baseline monitoring
3. `content-pipeline.json` -- Writer + Marketer, start content flow
4. `weekly-reporting.json` -- Finance + Orchestrator, performance visibility

Run health-checks and heartbeats for 48 hours before enabling content pipeline.
Verify heartbeats output HEARTBEAT_OK to workspace files (not Discord) before proceeding.

## Cron Format Notes
OpenClaw uses standard cron expressions (5-field): `minute hour day-of-month month day-of-week`
All times are UTC in the cron config -- convert from your local timezone.
Example: 9am CST (UTC-6) = 15:00 UTC = `0 15 * * *`

## Placeholder Reference
| Placeholder | Replace with |
|-------------|-------------|
| `[YOUR_AGENT_ID]` | Agent ID string (orchestrator, builder, writer, etc) |
| `[YOUR_TIMEZONE]` | Your local timezone (e.g., America/Chicago) |
| `[YOUR_CRON_EXPR]` | Standard 5-field cron expression |
| `[YOUR_CHANNEL_ID]` | Discord channel ID for this agent |
| `[YOUR_REPO_PATH]` | Absolute path to your git repo |
