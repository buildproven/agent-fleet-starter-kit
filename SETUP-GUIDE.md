# Fleet Setup Guide

Step-by-step instructions for deploying your AI agent fleet on OpenClaw.

---

## Prerequisites

- OpenClaw installed and running (`openclaw gateway status`)
- A Discord server with bot configured
- GitHub account (for git-controlled data storage)
- Node.js 18+ (for OpenClaw runtime)

---

## Phase 1 — OpenClaw Install & Config

**1.1 Install OpenClaw**
Follow the official docs at https://openclaw.ai/docs/install

**1.2 Verify gateway is running**
```bash
openclaw gateway status
# Should show: gateway running on port 18793
```

**1.3 Set up your Discord bot**
- Create a Discord application at https://discord.com/developers/applications
- Add bot to your server with the following permissions:
  - Read Messages, Send Messages, Manage Channels
- Copy the bot token to your OpenClaw config

**1.4 Create Discord channels for each agent**
Create one channel per agent role. Copy the channel IDs — you'll need them in SOUL.md:
```
#orchestrator
#builder
#writer
#researcher
#marketer
#ops
#finance
```

---

## Phase 2 — Create Agent Workspaces

**2.1 Create workspace directories**
```bash
# For each agent role you're deploying:
mkdir -p /home/node/.openclaw/agents/orchestrator/workspace/{tasks,memory}
mkdir -p /home/node/.openclaw/agents/builder/workspace/{tasks,memory}
mkdir -p /home/node/.openclaw/agents/writer/workspace/{tasks,memory}
mkdir -p /home/node/.openclaw/agents/researcher/workspace/{tasks,memory}
mkdir -p /home/node/.openclaw/agents/marketer/workspace/{tasks,memory}
mkdir -p /home/node/.openclaw/agents/ops/workspace/{tasks,memory}
mkdir -p /home/node/.openclaw/agents/finance/workspace/{tasks,memory}
```

**2.2 Copy SOUL.md templates**
```bash
# Copy each agent's SOUL.md from this kit to the workspace
cp agents/orchestrator/SOUL.md /home/node/.openclaw/agents/orchestrator/workspace/
cp agents/builder/SOUL.md /home/node/.openclaw/agents/builder/workspace/
# ... repeat for all roles
```

**2.3 Copy HEARTBEAT.md and TOOLS.md**
```bash
cp agents/orchestrator/HEARTBEAT.md /home/node/.openclaw/agents/orchestrator/workspace/
cp agents/orchestrator/TOOLS.md /home/node/.openclaw/agents/orchestrator/workspace/
# ... repeat for all roles
```

**2.4 Initialize MEMORY.md for each agent**
```bash
for role in orchestrator builder writer researcher marketer ops finance; do
  echo "# MEMORY.md — ${role^} Agent" > /home/node/.openclaw/agents/$role/workspace/MEMORY.md
  echo "## Patterns & Learnings" >> /home/node/.openclaw/agents/$role/workspace/MEMORY.md
  echo "_No entries yet. First task outcomes will be written here._" >> /home/node/.openclaw/agents/$role/workspace/MEMORY.md
done
```

---

## Phase 3 — Customize SOUL.md

Open each agent's SOUL.md and replace the following placeholders:

| Placeholder | Replace with |
|---|---|
| `[YOUR_BUSINESS]` | 1-2 sentence description of what your business does |
| `[YOUR_CHANNEL_ID]` | Discord channel ID for this agent |
| `[YOUR_TIMEZONE]` | Your local timezone (e.g. `America/Chicago`) |
| `[YOUR_BUSINESS_HOURS]` | Hours for automated reports (e.g. `13:00-17:30`) |
| `[YOUR_WEBHOOK_URL]` | P0 escalation webhook (optional — can use Discord channel) |
| `[YOUR_NAME]` | Your name (human in the loop, L4 escalation target) |

**Customization tips:**
- The PURPOSE section should reflect what THIS agent does for YOUR business
- The SCOPE section tells the agent what it owns and what to leave alone — be specific
- The PERSONALITY section is optional but makes agents feel like a coherent team
- Keep SOUL.md under 120 lines — longer = more confusion, not more capability

---

## Phase 4 — Set Up Discord Routing

**4.1 Configure agent channels in OpenClaw**

Edit your OpenClaw config to route each agent to its channel:
```yaml
# ~/.openclaw/config.yaml (structure may vary by version)
agents:
  orchestrator:
    channel: "YOUR_ORCHESTRATOR_CHANNEL_ID"
  builder:
    channel: "YOUR_BUILDER_CHANNEL_ID"
  # ... etc
```

**4.2 Test basic routing**
Send a test message to each agent's channel and verify OpenClaw routes it correctly.

---

## Phase 5 — Configure First Cron Jobs

Use the templates in `cron-patterns/` as starting points.

**5.1 Daily heartbeat (start with this)**
```bash
# Import from cron-patterns/daily-heartbeat.json
# Replace placeholder values with your agent IDs and timings
openclaw cron create --file cron-patterns/daily-heartbeat.json
```

**5.2 Verify the cron is registered**
```bash
openclaw cron list
```

**5.3 Run a manual trigger to test**
```bash
openclaw cron trigger <cron-id>
```

**Start with heartbeats only.** Get them passing before adding content pipelines or reporting crons. Each heartbeat should complete silently and output `HEARTBEAT_OK` in the agent's workspace — not Discord.

---

## Phase 6 — Test Heartbeat

Before deploying content or reporting automation:

**6.1 Trigger each agent's heartbeat manually**
```bash
# Trigger orchestrator heartbeat
openclaw cron trigger heartbeat-orchestrator
```

**6.2 Check the workspace output**
```bash
cat /home/node/.openclaw/agents/orchestrator/workspace/memory/$(date +%Y-%m-%d).md
# Should contain a brief note about the heartbeat run
```

**6.3 Verify NO Discord posts were made**

The heartbeat should be completely silent. If an agent posts to Discord during heartbeat, that's a misconfiguration — review the SILENT HEARTBEAT RULE in HEARTBEAT.md.

**6.4 Repeat for all agents**

All 7 agents should complete heartbeat with HEARTBEAT_OK before proceeding.

---

## Phase 7 — Launch Autonomously

**7.1 Enable the full cron schedule**

Once heartbeats pass, enable the remaining cron patterns:
```bash
openclaw cron create --file cron-patterns/content-pipeline.json
openclaw cron create --file cron-patterns/weekly-reporting.json
openclaw cron create --file cron-patterns/health-checks.json
```

**7.2 Monitor for the first 48 hours**

Check Discord channels once or twice a day. A healthy fleet should be mostly quiet:
- Almost no messages in most agent channels
- Occasional P1/P0 alerts if something breaks
- Weekly summary reports during your configured reporting window

**7.3 Let it run**

If all heartbeats pass and the first few cron cycles complete without escalations, you have a working fleet. The agents will self-heal minor issues, write learnings to MEMORY.md, and improve over time.

---

## Common Issues

**Agent posts too much to Discord**
→ Check POSTING RULE in SOUL.md. Most output should go to files, not Discord.

**Agents not responding to sessions_spawn**
→ Verify agent IDs match exactly. Check OpenClaw gateway is running.

**Heartbeat not outputting HEARTBEAT_OK**
→ Agent found something actionable. Check workspace/memory/ for details.

**Agents posting to wrong channels**
→ Verify channel IDs in SOUL.md match your actual Discord channels.

---

## Reference

- [FLEET-RULES.md](./FLEET-RULES.md) — The behavioral contract
- [cron-patterns/](./cron-patterns/) — Job templates
- OpenClaw docs: https://openclaw.ai/docs
